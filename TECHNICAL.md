# Technical notes

How this module reads real temperatures on a Power Mac G4 MDD (PowerMac3,6) under Mac OS 9,
and why it works where the older approach doesn't.

## Why not the on-chip TAU?

The PowerPC 744x/745x ("G4") has a Thermal Assist Unit, an on-die thermal sensor read through
special-purpose registers (THRM1/2/3). It's what *Jeremy's CSM Bundle* temperature module uses.
There are two independent reasons it is not an option here:

1. **It can't be read from a Control Strip module at all.** THRM1/2/3 (and ICTC) are *privileged*
   SPRs, and Mac OS 9 runs application / Control-Strip code in **user mode** (problem state). Any
   `mfspr`/`mtspr` to them raises a privilege violation (System Error type 7) that takes the whole
   Control Strip down. Reading the TAU would require a native driver running in supervisor mode,
   not an `sdev`.
2. **Even if it could, it's a dead end on these Macs.** Motorola disabled/deprecated the TAU on
   the MPC7450/7451/7455 family (the MDD's CPU), and where it does respond it is wildly inaccurate
   (±12 °C on paper, far low in practice).

So we read the board's dedicated I²C sensors instead. (Earlier builds carried a gated TAU
fallback; it was removed once the user-mode fault above was confirmed on a Titanium PowerBook.)

## Sensor topology

The MDD carries two temperature sensors on the **Uni-N I²C bus** (the I²C cell inside the
Uni-N/U2 memory controller, an implementation Apple/Linux call "KeyWest"):

| Sensor  | Part    | 7-bit addr | Measures            |
|---------|---------|-----------|---------------------|
| CPU     | DS1775  | `0x49`    | CPU temperature     |
| Case    | ADM1030 | `0x2c`    | Case/ambient + fan  |

This matches Linux's `drivers/macintosh/therm_windtunnel.c`, which is gated on
`of_machine_is_compatible("PowerMac3,6")` and binds the DS1775 as the CPU sensor and the
ADM1030 as the case sensor + fan controller.

The addresses and the I²C controller were confirmed on the actual machine at the Open Firmware
prompt (see [`probe/OF-RECON.md`](probe/OF-RECON.md)). Note the DS1775 is strapped to `0x49`
(not the part's nominal `0x48`); OF reports the child nodes with 8-bit unit addresses
(`temp-monitor@92` = `0x92` = `0x49`<<1, `fan@58` = `0x58` = `0x2c`<<1).

## Finding and mapping the controller

Mac OS 9 exposes the Open Firmware device tree through the **Name Registry**. The module:

1. Iterates the registry (`RegistryEntryIterateCreate` / `RegistryEntryIterate`) looking for a
   node whose `compatible` property contains `uni-n-i2c`.
   - **Gotcha:** pass `kRegIterDescendants` on the *first* `RegistryEntryIterate` call and
     `kRegIterContinue` on every call after. Passing `kRegIterDescendants` each time re-descends
     from the just-returned node and dead-ends after a few nodes. (`RegistryEntrySearch` hides
     this because it loops internally.)
2. Reads the node's `AAPL,address` property (a pre-mapped **logical** address you can
   dereference directly, as Apple's *Designing PCI Cards and Drivers* documents) and
   `AAPL,address-step` (0x10 here). On this machine `AAPL,address` = `0xf8001003`.
3. Register *n* is then a byte at `base + (n << log2(step))`. If `AAPL,address` were absent,
   the physical `reg` base + the observed +3 byte-lane offset is the fallback.

Classic Mac OS has no memory protection, so a normal application (or Control Strip module) can
read this memory-mapped I/O directly, with no driver required.

## The KeyWest I²C register interface

Eight byte-wide registers, ported from Linux `arch/powerpc/platforms/powermac/low_i2c.c`:

```
mode(0) control(1) status(2) isr(3) ier(4) addr(5) subaddr(6) data(7)
```

- **mode**: `STANDARD 0x04`, `STANDARDSUB 0x08`, `COMBINED 0x0C`; bus speed in the low bits
  (`0` = 100 kHz, `1` = 50 kHz, `2` = 25 kHz), channel in the high nibble.
- **control**: `AAK 0x01`, `XADDR 0x02` (kick off a framed transfer), `STOP 0x04`, `START 0x08`.
- **status**: `BUSY 0x01`, `LAST_AAK 0x02` (last byte was ACK'd).
- **isr**: `DATA 0x01`, `ADDR 0x02`, `STOP 0x04`, `START 0x08`.

A read is driven as a small polled state machine, with no interrupt handler needed. For a register
read we use **COMBINED** mode (write the sub-address/pointer, repeated-start, read the data):

```
write isr := isr                     ; clear stale flags
write mode := COMBINED | speed | chan
write addr := (dev<<1)|1             ; read address
write subaddr := register
write control := XADDR               ; go
loop:
  isr = poll(isr)
  if ADDR: if !LAST_AAK -> NAK (no device); else start reading (set AAK if >1 byte left)
  if DATA: read data; on the 2nd-to-last byte clear AAK to NAK the last
  if STOP: done
  write isr := isr                   ; ack serviced flags
```

- **DS1775** temperature: pointer register `0`, two bytes, big-endian, signed two's-complement
  8.8 fixed-point (MSB = whole °C, MSB of the low byte = 0.5 °C). e.g. `0x2780` = 39.5 °C.
- **ADM1030** case temperature: register `0x0A`, one signed byte, 1 °C/LSB.

## The fan-tachometer finding (why there's no RPM readout)

The ADM1030 measures fan speed, but the tachometer counter must be enabled via CONF2 (`0x01`)
bit `0x04`, and Apple's firmware leaves it off (its automatic fan control is temperature-based
and never reads the tach back). The Linux `adm1031` driver documents that bit as
measurement-only.

On the test machine, enabling it (a read-modify-write that set only `0x04`, preserving all
other bits, never touching the CONF1 fan-control register) **audibly disturbed the fan** (it
began pulsing/hunting) and still produced no valid count. Whether that's an ADM1030-specific
quirk (PWM-driven fans need the drive gated to read a clean tach) or something else, the
conclusion was the same: reading fan RPM requires writing to the controller that keeps the CPU
alive, and it reacted badly. So fan RPM was dropped and the module is strictly read-only. The
change is reversible (the config register is volatile: a full power-off restores firmware
defaults), which is how the test machine was recovered.

## Control Strip module notes

- It's an `'sdev'` code resource: a native PowerPC PEF wrapped in a Mixed Mode routine
  descriptor (`ProcInfo 0x00003FF0` for `pascal long f(long, long, Rect*, GrafPtr)`).
- A Control-Strip-loaded PEF does **not** get its writable-data section instantiated, so
  mutable fragment globals crash the whole Control Strip. All per-instance state lives in a
  heap block returned from `sdevInitModule` as the refCon and handed back as `params`.
- The sensor read runs on the periodic tickle, throttled to ~2 s via `TickCount`.

### Sharing the controller (test build 1.9t1)

On the 15-inch aluminum PowerBook G4, other OS 9 software uses the same KeyWest controller as
the ADT7460: a keyboard-backlight extension (the light sensor, channel 0) and a CPU-speed
control panel whose heat brake reads the ADT7460 during games. The register interface above
has one set of registers for the whole controller, so two programs whose transfers interleave
corrupt each other's. In 1.9t1 each ADT746x read runs inside a secondary interrupt handler,
called with `CallSecondaryInterruptHandler2` from the Control Strip's periodic call. OS 9 runs
one secondary interrupt handler at a time, and the other two programs make their transfers the
same way, so no transfer can start while another is in progress. This holds only with virtual
memory off: with it on, the module's code and the caller's stack could be paged out, so the
reads stay at task level as in 1.9. If the call is refused, that one read is made at task
level too. The DS1775 and MAX6642 paths are unchanged.

## Universal backends (auto-detection)

At load, `detect_backend()` first looks for an ADT746x that the device tree names (next
section). If there is none, or it does not answer, it probes the memory-mapped I²C controller it
found for a sensor, first match wins (a probe "succeeds" when the device ACKs; an absent device
just NAKs the address phase, which is the normal "not fitted" result, not an error):

| Order | Backend | Address | Read |
|-------|---------|---------|------|
| 1 | DS1775 (+ ADM1030 case) | `0x49` / `0x2c` | reg 0 (2 bytes, 8.8) / reg `0x0A` (1 byte) |
| 2 | MAX6642 | `0x4A`* | remote (CPU) reg `0x01`, local reg `0x00`, 1 °C/LSB |
| 3 | ADT7460 / ADT7467 | `0x2E`, channel 0 | remote1 (CPU) `0x25`, local `0x26`; part from ID reg `0x3D` |
| 4 | none | (none) | display `n/a` |

### ADT746x from the device tree (1.9)

Linux's `therm_adt746x` does not search for the chip: it takes the chip's place from the device
tree, and 1.9 does the same. The module walks the Name Registry for a node whose `compatible`
contains `adt7460` or `adt7467` and reads its `reg`, which Apple encodes as the I²C channel in
bits 8-11 and the 8-bit bus address below them. If the node's parent is an `i2c-bus` node, the
channel is that parent's `reg` instead, and the controller is the node above it. The controller
must be a memory-mapped KeyWest (`compatible` containing `keywest-i2c` or `uni-n-i2c`, with an
`AAPL,address`), so a sensor on the PMU's I²C bus (`pmu-i2c`, as on the Mac Mini) is skipped.
The bus speed comes from the controller's `AAPL,i2c-rate`: 100 or 50 kHz when it says so, and
25 kHz for any other value or when the property is absent, as in Linux's `low_i2c.c`. The module
then reads the ID register `0x3D` there, and uses that place only if the read succeeds;
otherwise it falls back to the fixed probes above, unchanged from 1.8. When the chip does answer
where the tree says, the module causes no NAK on that machine at all.

On a 15-inch aluminum PowerBook G4 (PowerBook5,4) the node is `fan` under `uni-n`'s `i2c`, with
`reg` `0x15c`: channel 1, 8-bit address `0x5c`, so 7-bit `0x2E`, at 100 kHz. The fixed probes
only ever tried channel 0, which is why 1.8 showed `n/a` there. The chip's three temperature
inputs, as the device tree labels them:

| Register | Input | Device-tree label | Shown as |
|----------|-------|-------------------|----------|
| `0x25` | remote 1 | CPU/INTREPID BOTTOMSIDE | CPU |
| `0x26` | local | CPU BOTTOMSIDE | Case |
| `0x27` | remote 2 | PWR SUPPLY BOTTOMSIDE | (not shown) |

Each is one signed byte, 1 °C per LSB, and `0x80` (-128 °C) is treated as no reading. The local
sensor sits by the CPU and idles around 53 °C, so on this chip the Case reading turns red at the
CPU threshold. As everywhere else, the module only reads the chip.

The DS1775 path resolves its second ("case") reading lazily, one probe per tick, so a NAK is never
immediately followed by another i2c transaction (that back-to-back pattern wedged an early build
of the KeyWest engine). It first looks for an **ADM1030** case sensor on channel 0 (the MDD /
FW800); if none answers it tries a **second DS1775 on channel 1** (the 667 DVI Titanium carries one
there, reading ~41 °C, surfaced as the Case reading); if neither is present the label reads plain
*Sensor: DS1775* and the Case item is disabled. Once resolved, steady state issues no NAKs at all.
All backends are **read-only**; the alert + peak tracking run in the shared read path so they work
regardless of backend. The DS1775 path is hardware-verified (MDD, and both the case-via-ADM1030 and
case-via-channel-1-DS1775 variants on a 667 DVI Titanium), and since 1.9 so is the ADT path,
found through the device tree on a 15-inch aluminum PowerBook G4. The register maps follow Linux
(`drivers/hwmon/adm1031.c`, `drivers/macintosh/therm_adt746x.c`); the MAX6642 path is ported
from its datasheet and awaits testers.

### There is no on-chip TAU backend

An earlier version had a TAU fallback. It was removed: reading the THRM SPRs needs a *privileged*
instruction, and OS 9 runs Control-Strip code in **user mode**, so `mfspr/mtspr` on THRM1 raises a
privilege violation (System Error type 7) that crashes the whole Control Strip, on *any* CPU, not
just the 745x that lack the registers. (This was mis-diagnosed at first as an illegal-instruction
fault gated by CPU type; a Titanium PowerBook test showed it faults regardless, because the fault
is the privilege level, not the opcode.) Reading the TAU would require a supervisor-mode driver,
and it is inaccurate anyway (see the top of this document), so the board's I²C sensors are used
exclusively.

## Why the Mac Mini G4 is out of reach from OS 9

The Mini G4 (PowerMac10,1) *does* have a MAX6642, but the device tree shows its `temp-monitor`
node is a child of **`pmu-i2c`**, a bus with no `AAPL,address` (not memory-mapped). It's behind
the **PMU**. Confirmed on hardware: the MAX6642 never ACKs on either memory-mapped KeyWest bus
(all channels, both byte-lane bases), and `pmu-i2c`'s only readable path is via PMU commands.

Reading it means i2c-over-PMU (Linux does this via `via-pmu`: `PMU_I2C_CMD` + a
`{bus, mode, address, sub_addr, count, …}` header, send-then-poll). The protocol is known, but
**OS 9 provides no way to send raw PMU commands** on New-World machines: `Power.h` exposes only
the high-level Power Manager (battery/sleep/CPU-speed), and the old `PMgrOp` raw-command path was
Old-World-PowerBook-only. And since the Mini never officially ran OS 9, there's no Apple OS 9
thermal code to borrow. So the Mini's sensor is genuinely unreadable from OS 9 at runtime.

**Open Firmware can read it, though**: OF ships its own `pmu-i2c` driver. The `temp-monitor`
node exposes `.temp` / `read-reg`, so a boot-time spot-check works (see the README). This is how
the Mini's readings were confirmed: `.temp` → `Loc Temp 53 / Rem Temp 46` (°C), matching
`read-reg` 1 (remote/CPU) = `0x2e` = 46 and reg 0 (local) = `0x35` = 53.

\* Note the doc-supplied MAX6642 address (`0x4A`, KeyWest) did not match real hardware; on the
Mini the device tree reports the MAX6642 on the PMU bus at a different address entirely. That is another
reason to run `CPUTempProbe` on any new machine before trusting a table.
