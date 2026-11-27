# VOL-1 — Development Build Guide

> Internal reference. The public README lives at the repo root. This document goes deeper: full derivations, PCB rules, firmware skeletons, dimensional table, day-by-day timeline, and risk register.

---

> ## ⚑ FREEZE STATUS — MkI mechanical & power locked (2026-06-27)
>
> This session froze the mechanical design and the power architecture so layout, schematic, and enclosure can start. **Where any older number below conflicts with this banner or with §6A, §6A wins.** §6A is written for someone new to mechanical builds — every term is explained.
>
> **Locked decisions:**
> 1. **Blade is single-sided radial, ~33 × 100 mm** (not 15 mm wide). The old "12 columns across 15 mm" is physically impossible — APA102C-2020 LEDs are 2.0 mm wide, so 12 of them need ~28 mm. New swept image volume ≈ **Ø 64 mm × 100 mm** (4× bigger than the old Ø15).
> 2. **Two-board rotor** (matches Nick's Electronics): a horizontal **rotor disc** carrying the receive coil (centered on the axis), the down-facing IR sensor, the hub and the ESP32; plus a vertical **blade** carrying only the 144 LEDs. They join at a right angle. See §6A.
> 3. **Direct-drive on the motor's own shaft.** The 2× 683ZZ bearings and the separate 3 mm shaft are **removed** from the BOM. **Measured shaft = 6 mm long × 2 mm dia** (RF-310 stock) — short, so the design now seats the motor face flush with the lid **top** (all 6 mm usable), runs a ~1.2 mm air gap, and grips ~5 mm in the hub. The thin shaft is now the **#1 mechanical risk** (overhung wobble); a **≥10 mm long-shaft motor is the low-risk upgrade** — see §6A.3.
> 4. **Power = Qi inductive, off-the-shelf matched module pair (Option A).** Stationary Qi **TX module** in the base, Qi **RX module** on the rotor disc → clean regulated 5 V. The bare-coil + MB6S-bridge DIY rectifier path is **dropped** (a real Qi transmitter won't power a passive coil — it needs the receiver's digital handshake).
> 5. **Dome:** clear **cast-acrylic tube, 75–80 mm ID × 130 mm.** Base enclosure grows to **Ø 95 mm OD** to suit the bigger display.
> 6. **Electrical fixes to fold into the schematic (detail in §6A.10):** flyback diode 1N4148W → **SS34 (3 A Schottky)**; rotor 3.3 V via a small **buck** (not the RT9013 LDO) to save power; add an **LM393 comparator** to square the TCRT5000 pulse and a small comparator on the rotor IR sensor; add a **rotor programming header**; **2200–3300 µF** rotor bulk cap; drive the base IR beacon through a **39 Ω** resistor at the same 15 mm radius as the rotor's IR window.
>
> **Prior art cross-checked:** [Nick's Electronics](https://www.hackster.io/news/build-your-own-3d-volumetric-display-for-under-50-9709a9b0a892) (same two-board + inductive architecture; his off-center coil caused imbalance → we center ours), [mitxela POV Candle](https://mitxela.com/projects/candle) (direct-drive; his thin printed holder cracked → we print thick), [James Brown volumetric POV](https://www.hackster.io/news/james-brown-publishes-a-bill-of-materials-for-his-impressive-volumetric-pov-display-432f3d46b481) (dome + counterweight).
>
> **`S_shaft` — RESOLVED (measured):** **6 mm long × 2 mm dia.** Shorter than ideal (we'd wanted ~9–10 mm), so the design now seats the motor face flush with the lid top to use all 6 mm, runs a ~1.2 mm air gap, and grips ~5 mm in the hub. See §6A.3 for the revised budget and the longer-shaft upgrade option.

---

## 0. Quick numbers

| | |
|---|---|
| Blade | 33 × 100 × 1.6 mm, FR-4 — single-sided radial (see §6A) |
| LED matrix | 12 × 12 APA102C-2020 = 144 LEDs |
| Voxel budget | ~17,280 (144 LEDs × 120 angular slices) |
| Rotor speed | 1800 RPM = 30 Hz |
| Column dwell | 33.3 ms / 120 slices = 278 µs/slice |
| SPI clock needed | ≥ 16 MHz (spec at 20 MHz) |
| Rotor MCU | ESP32-S3-MINI-1 (N8R2) — 8 MB flash, 2 MB PSRAM, 240 MHz |
| Base MCU | STM32G031K8T6 — 64 MHz Cortex-M0+ |
| Power link | Qi-compatible 5 W, 125 kHz, 1–3 mm gap |
| Input | USB-C 5 V 3 A via TPS54302 buck |
| Rotor power | ~4 W avg, ~7 W peak (brightness-capped at 25%) |
| Enclosure | 3D-printed PETG base (Ø95 mm OD), clear acrylic dome 75–80 mm ID × 130 mm (see §6A) |
| BOM estimate | ~₹ 6,600 (one-off prototype, India) |

---

## 1. Concept

A thin vertical PCB — the **rotor blade** — carries a 12 × 12 APA102C matrix on its front face. The blade mounts onto a motor shaft through a hole at its centerline. The motor sits in a stationary cylindrical **base** below. When the motor spins, the blade rotates about its vertical axis; each row of LEDs sweeps a circle at its height. 144 stacked circles produce a hollow cylindrical voxel volume the eye perceives as a solid 3D image.

Two physical domains:
- **Stationary base** — AC power, motor drive, motor speed control, IR emitter for rotor sync
- **Spinning rotor** — LED matrix and rendering

They communicate only through:
- A **Qi-style inductive power link** (base → rotor)
- **Two independent IR optical paths** (one each direction) for angular alignment

No slip rings. No wires across the rotating boundary.

---

## 2. Geometry & budget derivations

### Display geometry

| Parameter | Value |
|---|---|
| Blade | 15 × 100 mm |
| Column spacing | ~1.1 mm (12 LEDs across 15 mm, minus margins) |
| Row spacing | ~7.5 mm (12 rows across 100 mm, minus margins) |
| Angular slices | 120 per revolution (3° per slice) |
| Voxel budget | 144 × 120 = ~17,280 |
| Swept volume | Ø 15 mm × 100 mm cylinder |

### Bandwidth sanity check

APA102C frame = 32 bits/LED. 144 LEDs × 32 bits = **4,608 bits per column update**.

At 20 MHz SPI: 4608 / 20,000,000 = **230 µs per update** — well within the 278 µs column dwell budget at 1800 RPM.

At 8 MHz SPI that stretches to 576 µs, which only fits ~58 slices (6° resolution). Still above the perceptual threshold, but spec at **20 MHz** for headroom.

### Power sanity check

APA102C-2020 peak: ~20 mA/LED at full white.
- 144 LEDs × 20 mA × 5 V = **14.4 W worst case**
- At 25% global brightness cap + ~20% column duty: **~4 W average**
- Peak transient (one full-white column update): ~7 W

The Qi 5 W link delivers ~3.5 W at 2 mm gap in practice. **Firmware must enforce the 25% brightness cap unconditionally.** The 1000 µF bulk cap on the rotor smooths column-update spikes.

### Why 1800 RPM and not 6000

The earlier reference doc targeted 6000 RPM. This was changed to 1800 for four reasons:

1. Centripetal force scales as ω² — 1800 RPM is **11× easier on balance and bearings** than 6000 RPM
2. mitxela's Candle runs at ~1800 RPM and looks great
3. 30 Hz × 120 slices is well above the perceptual flicker threshold
4. Safety implications of a 1800 RPM blade are dramatically lower than 6000 RPM

3000 RPM is achievable as a post-MkI upgrade if the mechanical build is clean.

### Why 12 × 12 and not 12 × 10

12 × 12 gives square angular/vertical resolution per degree, which looks better. The reference doc used 12 × 10 under different RPM assumptions. With 1800 RPM and 120 slices at 3°/slice, 12 columns is the right aesthetic match for 12 rows.

---

## 3. System architecture

```
ROTOR BLADE  (spins at 1800 RPM)
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│         12 × 12 APA102C matrix  (front face)                │
│                  │                                          │
│                  │ SPI @ 20 MHz                             │
│                  ▼                                          │
│         ESP32-S3-MINI-1  ◄── IR sync pulse (phototransistor │
│         (dual-core, WiFi)        pointed DOWN, through hole  │
│                  ▲               in PCB underside)          │
│                  │ 3.3 V                                    │
│         RT9013 LDO                                          │
│                  ▲                                          │
│                  │ 5 V                                      │
│         Bridge rectifier + 1000 µF bulk                     │
│                  ▲                                          │
│         RX coil (horizontal, near shaft)                    │
└─────────────────│───────────────────────────────────────────┘
                  │
                  │  ≈ ≈ ≈  Qi-compatible 5 W inductive link
                  │         125 kHz, 1–3 mm gap
                  │
┌─────────────────│───────────────────────────────────────────┐
│         TX coil (flush top face of base)                    │
│                  ▲                                          │
│         Class-E driver (Qi TX module or discrete)           │
│                  ▲                                          │
│         5 V rail ┼──► Brushed DC motor ◄── N-ch MOSFET      │
│                  │    (RF-310FA)             ▲              │
│                  │                           │ PWM          │
│                  │                  STM32G031K8             │
│                  │                           ▲              │
│                  │                           │              │
│                  │                  TCRT5000 IR sensor      │
│                  │                  (aimed UP at rotor      │
│                  │                  underside reflector tab)│
│                  │                                          │
│                  │                  IR LED (aimed UP        │
│                  │                  through aperture)       │
│                                                             │
│         USB-C ──► TPS54302 buck ──► 5 V rail                │
└─────────────────────────────────────────────────────────────┘
BASE PCB  (stationary)
```

### The two independent IR paths

This is the part most people get wrong. The base has two IR components doing two different jobs, and the rotor has one doing a third:

| Location | Component | Direction | Purpose |
|---|---|---|---|
| **Base** | IR LED (TSAL6200) | points **UP** | Continuous-on optical beacon for the rotor |
| **Base** | TCRT5000 reflective sensor | points **UP** | Reads white-soldermask reflector tab on rotor underside — **motor speed feedback** |
| **Rotor** | Phototransistor (TEFT4300) | points **DOWN** | Sees base's IR LED once per rev through cutout — **image angular sync** |

The two paths are completely decoupled electrically. The reflector tab and IR window are at the same angular position on the rotor (so both fire near-simultaneously each revolution), but nothing in firmware depends on that coincidence. Each MCU uses its own IR pulse independently.

---

## 4. Why X over Y

**1800 RPM, not 6000.** See §2 above.

**APA102C over WS2812B / SK9822.** APA102C uses a real SPI clock — no protocol jitter, no microsecond timing, DMA-friendly. WS2812B requires timing-critical one-wire protocol that eats ISR budget on a rotating MCU with hard real-time constraints. SK9822 is APA102C-compatible but rarer. APA102C-2020 is the right answer.

**ESP32-S3 + STM32G031 (two MCUs), not one MCU with slip rings.** Slip rings at 1800 RPM wear, introduce electrical noise, and add a single point of mechanical failure. Modulating data onto the inductive link is elegant but adds firmware complexity on both ends. Two cheap optoelectronic paths is the right engineering trade.

**Qi-compatible coils, not a custom inductive design.** Custom coil winding and Class-E design is possible but expensive in time. A $3 Würth Qi coil pair gets this done. The balance problem (unique to this project) is where design time should go, not re-deriving a power-transfer topology with a reference solution.

**Two separate firmwares, not a shared codebase.** The rotor and base MCUs share no code, no build system, no test harness. A monorepo `common/` directory would create accidental coupling. Each MCU has its own folder and its own definition of "the protocol" (which is: "an IR pulse arrived").

**Shape-as-a-function, not voxel-file-format.** Each renderable shape is a C++ class implementing `RGB sample(float theta, float y)`. No voxel buffers to upload, no file format, no parser. WiFi endpoint switches between compiled-in shapes at runtime. Trades flexibility for simplicity — the right call for MkI.

**Brightness capped at 25% globally in firmware.** 144 LEDs × 20 mA at full white = 2.88 A peak. No 5 W inductive link will deliver that. The cap is in firmware, enforced unconditionally, and protects the rotor rail from collapsing during bright frames.

---

## 5. Full BOM

### Rotor

| Component | Part | Function | Qty | Notes |
|---|---|---|---|---|
| Rotor MCU | ESP32-S3-MINI-1 (N8R2) | Render + LED drive + WiFi | 1 | LCSC C2913202. 8 MB flash, 2 MB PSRAM |
| LEDs | APA102C-2020 | 12 × 12 RGB matrix | 144 | LCSC C2761795. Order 170 for spares |
| Qi RX module | Off-shelf 5 W Qi RX board (e.g. Adafruit #1407 RX) | Coil + rectifier + regulator + handshake → clean 5 V | 1 | **Option A (locked).** Replaces bare coil + DIY rectifier. Mount centered on spin axis (§6A) |
| ~~Bridge rectifier MB6S~~ | **REMOVED** | — | 0 | Rectification is inside the Qi RX module now |
| Bulk cap | 1000 µF / 10 V low-ESR | Post-rectifier smoothing | 1 | Panasonic FR series |
| 3.3 V LDO | RT9013-33GB | Logic rail, 500 mA | 1 | SOT-23-5, good PSRR |
| Phototransistor | TEFT4300 | IR sync receive, 950 nm | 1 | Side-view 3 mm package, fast response |
| Decoupling caps | 100 nF 0402 + 10 µF 0805 | Per-LED and per-MCU | ~30 | 100 nF per 6 LEDs; 10 µF at each rail |
| Resistors | Assorted 0402 | Pull-ups, bias, status LED | ~10 | |

### Base

| Component | Part | Function | Qty | Notes |
|---|---|---|---|---|
| Base MCU | STM32G031K8T6 | Motor PID | 1 | LCSC C529106. LQFP-32, 64 MHz M0+ |
| Motor | RF-310FA-11400 (or similar) | Brushed DC, **2 mm × 6 mm shaft (measured)** | 1 | 3–6 V rated, 6000–8000 RPM no-load. Buy 3×. **A ≥10 mm long-shaft variant is the preferred upgrade** — the 6 mm stock shaft is tight (see §6A.3). |
| Motor MOSFET | AO3400A | N-ch low-side switch | 1 | 5.8 A, V_GS(th) ~1 V, SOT-23 |
| Flyback diode | **SS34** (3 A Schottky) | Motor back-EMF clamp | 1 | SMA. 1N4148W (0.3 A) too small for motor inrush — see §6A.10 |
| Motor decoupling | 100 nF + 10 nF ceramic | Commutation noise kill | 2 | Directly across motor brush terminals |
| TX coil | Würth 760308100110 | Qi 5 W transmit, 6.3 µH | 1 | Pair with 100 nF resonance cap |
| TX driver | Off-shelf Qi TX module | 125 kHz Class-E driver | 1 | Adafruit #1459 or similar. Custom Class-E is MkII. |
| TCRT5000 | Vishay TCRT5000L | Reflective speed sensor | 1 | Points UP at rotor underside |
| Base IR LED | TSAL6200 | 940 nm optical beacon | 1 | ~100 mA continuous, points UP |
| USB-C receptacle | GCT USB4105-GF-A | Power input | 1 | UFP, CC1+CC2 with 5.1 kΩ to GND |
| Buck converter | TPS54302DDCR | USB-C → 5 V @ 3 A | 1 | SOT-23-6. Alternative: AP63205 |
| SWD header | Samtec FTSH-105-01-L-DV | STM32 programming | 1 | 2×5, 0.05" pitch |

### Mechanical

| Component | Part | Qty | Notes |
|---|---|---|---|
| ~~Bearings 683ZZ~~ | **REMOVED** | 0 | Direct-drive uses the motor's own bearings — see §6A.1 |
| ~~Separate rotor shaft~~ | **REMOVED** | 0 | Use the motor's own shaft directly (`S_shaft` = 6 mm × 2 mm, measured — §6A.3). |
| Rotor hub | 3D printed PETG, 100% infill | 1 | Collet clamp, M2 set screw, brass heat-set inserts, flat on shaft — see §6A.5 |
| Enclosure shell + top lid | 3D printed PETG | 2 | **Not PLA** — softens near motor. Ø95 mm OD × ~50 mm. See §6A.4 |
| Safety dome | **Cast-acrylic** tube, 75–80 mm ID × 2–3 mm wall × 130 mm | 1 | Clear. Finger-guard + dust shield (projectile energy is low here). See §6A.7 |
| Counterweight | Steel/brass slug ~10 g + printed cradle | 1 | Balances the single-sided blade — see §6A.6 |
| Brass heat-set inserts | M2 + M3 | ~6 | Melt into printed parts for real threads — see §6A.4 |
| Fasteners | M2×6 mm, M3×8 mm grub screws | ~12 | Hub clamp, PCB mount, motor retention, dome |

### BOM cost estimate

| Line item | Estimate |
|---|---|
| Rotor BOM (LCSC) | ₹ 1,400 |
| Base BOM (LCSC + Qi TX module) | ₹ 1,800 |
| 2× PCBs (JLCPCB 5-piece order, rotor + base) | ₹ 1,500 |
| Motor + bearings + shaft | ₹ 600 |
| Enclosure + dome + fasteners | ₹ 800 |
| Spares / rework allowance | ₹ 500 |
| **Total** | **₹ 6,600** |

---

## 6. Mechanical design

> ⚠️ **SUPERSEDED by §6A (the frozen build guide below).** The stack-up sketch and numbers in this §6 reflect the *old* single-blade / bare-coil / separate-bearing concept. They're kept for history. For anything you actually build, use **§6A** — blade is single-sided 33 mm wide, rotor is a two-board disc+blade, drive is direct on the motor shaft (no 683ZZ), power is an off-the-shelf Qi module pair, dome is 75–80 mm ID.

### Full stack-up

```
                      AXIS OF ROTATION
                            │
                            │        ▲ +Z
 ┌────────────────────────────────────────────────┐
 │                                                │  ← Clear acrylic dome
 │                                                │    ID 70 mm, 3 mm wall
 │                   ┌───────────┐                │    130 mm tall
 │                   │  ROTOR    │                │  ← Rotor blade
 │                   │  BLADE    │                │    15 × 100 × 1.6 mm
 │                   │  12 × 12  │                │    144 APA102C front
 │                   │   LEDs    │                │    ESP32-S3 back
 │                   │  ESP32-S3 │                │    RX coil bottom
 │                   │  RX COIL  │                │
 │                   └────┬──┬───┘                │
 │                        │  │  ← motor shaft     │
 │  ┌─────────────────────┼──┼───────────────┐    │
 │  │      TX COIL  ⊙════╪══╪════⊙           │    │  ← Base PCB + top lid
 │  │  (flush top face, concentric with axis)│    │    80 mm OD disk
 │  │                     │  │               │    │
 │  │   TCRT5000 ▲        │  │   ▲ IR LED   │    │
 │  │   (up)              │  │   (up)        │    │
 │  │           ┌──────────┴──┴────────┐      │    │
 │  │           │  MOTOR (RF-310FA)   │      │    │  ← Motor in PETG pocket
 │  │           │  + 2× 683ZZ bearing │      │    │    24 mm OD × 28 mm deep
 │  │           └────────────────────┘      │    │
 │  │                                        │    │
 │  │  USB-C  STM32G031  Buck  Motor MOSFET │    │
 │  └────────────────────────────────────────┘    │
 └────────────────────────────────────────────────┘
 ←─────────────── 80 mm OD ──────────────────────→
```

### Key dimensions

| Element | Dimension | Tolerance / note |
|---|---|---|
| Rotor blade | 15 × 100 × 1.6 mm | Standard JLC 2-layer FR-4, 1 oz copper |
| Rotor center hole | Ø 2.2 mm | Motor shaft pass-through. Copper keep-out 2 mm radial around hole. |
| Rotor IR window | Ø 3 mm hole at 15 mm radius from center, on underside half | Through-hole, no copper. Phototransistor (TEFT4300) faces down through this. |
| Rotor reflector tab | 5 × 5 mm white soldermask exposed copper pad, angular-aligned with IR window | On underside. Seen by TCRT5000 from below. |
| Base PCB | Ø 78 mm disk, 1.6 mm | Fits inside 80 mm OD enclosure with 1 mm clearance |
| Base motor pocket | Ø 24.5 mm × 28 mm deep | 0.5 mm clearance on motor body, hold by friction + dab of epoxy |
| TX coil position | Flush-mounted in top lid, concentric with shaft axis | Coil inner diameter must clear 3 mm shaft + 2 mm margin |
| Coil gap | 1.5 mm nominal, 1–3 mm acceptable | Set by rotor hub height above base top surface |
| Motor shaft exposed | ~30 mm above motor body | Need clearance for RX coil on blade + blade height |
| Rotor vertical position | Blade bottom ~10 mm above base top, blade center ~60 mm | TX/RX coils close; blade CG above bearings |
| Dome ID | 70 mm | 5 mm min radial clearance from blade tip — actual clearance is ~27.5 mm, very generous |
| Dome height | 130 mm above base top | Covers full 100 mm blade + 10 mm lower clearance + 20 mm top |

### Rotor hub — the critical mechanical part

The 3D-printed hub connecting motor shaft to rotor PCB is where most amateur POV builds fail.

- **Collet-style clamp**: printed as a split cylinder with an M2 bolt that draws the two halves together around the motor shaft. PETG, 100% infill, 0.15 mm layer height.
- **Flat on motor shaft**: file or Dremel a ~0.3 mm flat along 5 mm of the motor shaft where the hub sits. The set screw bottoms on this flat. No flat = slip at startup torque.
- **PCB mating surface**: the hub has a flat circular face that the rotor PCB bonds to with cyanoacrylate + M2 bolt through the PCB center hole into a threaded insert in the hub.
- **Height offset**: hub dimensioned so that when seated, rotor PCB underside sits 10 mm above base top face (sets TX/RX coil gap at ~1.5 mm through coil thickness).
- **Threadlocker**: Loctite 243 on the M2 set screw after final alignment. Non-negotiable at 1800 RPM.

### Balance — every gram matters

At 1800 RPM (188.5 rad/s), a **1 g mass at 30 mm radius** produces a centripetal force of ~1.07 N at 30 Hz. That shows up as sinusoidal wobble at the bearing.

Layout rules for balance:
- LEDs are the heaviest population (144 × ~30 mg = 4.3 g). Distribute across the full 100 mm blade height.
- ESP32-S3-MINI-1 (~1 g): **back face, centered on rotation axis**.
- Bulk cap (~1.5 g): also centered.
- RX coil (~3 g): centered radially, near shaft at blade bottom.
- **Copper counterweight**: LED-loaded front face will be heavier. Add a 4 × 80 mm copper pour on back face opposite the LED column centerline. Calculate on final layout.
- **Trim pads**: 3× small through-hole pads at blade tip corners. After assembly, spin by hand on loose bearings; add micro-drops of solder until wobble is imperceptible.

> **Safety:** Do not run the rotor outside the acrylic dome above 300 RPM. A solder joint failure at 1800 RPM launches a 2020-size LED at ~14 m/s radially. The dome is eye protection.

---

## 6A. FROZEN MECHANICAL BUILD GUIDE (MkI) — written for a first mechanical build

> This is the authoritative mechanical spec. It assumes you know electronics but **not** mechanical/CAD jargon, so every term is explained the first time it appears. Hand §6A.2 (the master table) and §6A.4 (the printed parts) straight to whoever does the CAD and the PCB outlines.

### 6A.0 — Glossary (read once, refer back)

| Term | Plain meaning |
|---|---|
| **Rotor** | Everything that spins. | 
| **Stator / base** | Everything that stays still (the housing + motor body + base PCB). |
| **Blade** | The tall upright circuit board carrying the LEDs. It's what sweeps through the air to paint the image. |
| **Rotor disc** | A small flat circular board lying flat (horizontal) at the bottom of the rotor. It carries the receive coil, the hub, the down-facing IR sensor, and the counterweight. The blade stands up from it. |
| **Hub** | The small part that grips the motor shaft and holds the rotor onto it — like the part of a fan that clamps onto the motor. |
| **Shaft** | The round metal rod sticking out of the motor that spins. |
| **Bore** | A round hole. "2 mm bore" = a 2 mm round hole. |
| **Collet / collet clamp** | A split sleeve that wraps a shaft and is squeezed tight by a screw — grips all the way around instead of pressing on one point. |
| **Set screw / grub screw** | A small headless screw that threads through a part and pushes onto a shaft to lock it. (A "grub" screw is the same thing.) |
| **Flat (on a shaft)** | A small filed-flat spot on the round shaft so a set screw has something to bite that can't slip. |
| **Press-fit / interference fit** | A hole slightly *smaller* than the part, so it's forced in and held by friction. Needs exact sizing — risky when you can't reprint. |
| **Clearance fit** | A hole slightly *bigger* than the part, so it drops in easily and is then locked by a screw or glue. Forgiving — what we use. |
| **Heat-set insert** | A small brass threaded ring you melt into a 3D-printed hole with a soldering iron. Gives you real metal threads in plastic (printed plastic threads strip easily). |
| **Datum** | A single reference surface that other features are measured from. If two features share one datum, they line up reliably. |
| **Concentric / concentricity** | Two circles sharing the same center. The motor, coil, and dome must all be concentric with the spin axis. |
| **Runout** | How much something wobbles off-center as it spins. Low runout = spins true. |
| **Cantilever / overhung** | A part supported only at one end, sticking out into space (like a diving board). The blade is cantilevered above the motor — that's why balance matters. |
| **Center of gravity (CG)** | The balance point of an object. |
| **Counterweight** | A weight added opposite a heavy part so the spinning thing is balanced. |
| **First moment** | mass × its distance from the axis. To balance, the blade's first moment on one side must equal the counterweight's first moment on the other. |
| **Static balance** | Balancing by gravity while *not* spinning (e.g. on knife edges) — the heavy side rolls down. |
| **Flush** | Two surfaces at the same level, no step between them. |
| **Fillet / chamfer** | A rounded inside corner (fillet) or an angled cut edge (chamfer). Rounding inside corners stops cracks. |
| **Standoff** | A spacer pillar that holds a board a fixed distance off a surface. |
| **Tolerance** | How much a dimension is allowed to vary, e.g. "Ø25.0 ±0.2 mm". 3D prints typically come out ±0.2–0.3 mm, which is why we avoid press-fits. |
| **Air gap / coil gap** | The small empty distance between the two wireless-power coils. Smaller = more power transferred. We hold it at 1.5 mm. |

### 6A.1 — The big picture (what spins, what doesn't)

Two assemblies, connected only by the spinning shaft and an invisible wireless-power gap:

```
   ROTOR (spins ~1800 RPM)
   ┌──────────────────────────────────────┐
   │   ▌ BLADE  (upright, 33 × 100 mm)     │   ← 144 LEDs only. Stands up from the
   │   ▌  144 LEDs, facing outward          │     inner edge of the disc and reaches
   │   ▌                                    │     outward to a 32 mm radius.
   │   ▌                                    │
   │ ┌─▌────────────────────────┐          │
   │ │ ROTOR DISC (flat, Ø36 mm) │          │   ← Qi RX module (CENTERED on axis),
   │ │  RX coil · IR↓ · ESP32    │  ⚖ ←CW   │     down-facing IR sensor, ESP32, hub,
   │ │  HUB grips motor shaft    │          │     and a counterweight (CW) opposite
   │ └────────────┬─────────────┘          │     the blade.
   └──────────────┼───────────────────────┘
       1.5 mm air gap   ▼ motor shaft
   ┌──────────────┼───────────────────────┐
   │  TX coil (flush in lid, centered)     │   ← STATOR / BASE
   │  Motor in a pocket · base PCB ring    │
   │  USB-C 5V · STM32 · IR beacon/sensor  │
   └───────────────────────────────────────┘
   Clear acrylic dome (75–80 mm ID) slips over the whole rotor.
```

**Why two boards, not one?** Three things on the original single-blade plan were geometrically impossible: the wireless coil can't sit on a vertical blade (it has to lie flat, facing the base coil), the down-facing IR sensor can't point down through a vertical board, and the 1.5 mm coil gap can't coexist with a blade that starts 10 mm up. A horizontal disc at the bottom solves all three at once — and it's exactly what **Nick's Electronics** did. **His one mistake was putting the coil off to one side, which unbalanced it; we keep the coil dead-center on the spin axis.**

### 6A.2 — Master dimension table (this supersedes the older §6 "Key dimensions")

| Element | Frozen value | Plain meaning / why |
|---|---|---|
| **Blade** | 33 × 100 × 1.6 mm FR-4 | The upright LED board. 33 mm wide so twelve 2.0 mm LEDs fit in a radial row with spacing; 100 mm tall for the image height. |
| Blade inner edge | sits on the spin axis (radius 0) | The board's left edge is the rotation line; it reaches out to one side only ("single-sided"). |
| LED grid | 12 radial columns × 12 vertical rows = 144 | Columns go outward (set image diameter); rows go up (set image height). |
| Column pitch / radii | 2.5 mm; innermost LED at **r = 5 mm**, outermost at **r = 32 mm** | Each column draws a circle of its own radius as it spins. |
| Row pitch | ~8 mm over ~90 mm of height | |
| **Swept image volume** | cylinder **Ø 64 mm × ~95 mm tall** | The 3D space the image appears in. (Old doc said Ø15 — that was the impossible-geometry error.) |
| **Rotor disc** | Ø 36 mm × 1.6 mm FR-4 | Flat board at the bottom of the rotor. Big enough to hold the Qi RX module, hub, IR sensor at r=15 mm, and counterweight. |
| Qi RX module | mounted on disc underside, **centered on axis** | Centering keeps the rotor balanced (Nick's lesson). |
| Down-facing IR sensor + window | Ø3 mm window at **r = 15 mm** on the disc | Sees the base IR beacon once per turn → image sync. |
| Reflector tab | white pad at r = 15 mm on disc underside | Seen by base TCRT5000 → motor speed. |
| **Coil air gap** | **1.2 mm** (1–2 mm OK) | Tightened from 1.5 mm to save shaft length — set by the hub's disc-seat shoulder (§6A.5). |
| **Counterweight** | ~10 g start, trimmed to balance, opposite the blade | Cancels the heavy one-sided blade. |
| **Base PCB** | Ø 88 mm disk, 1.6 mm, central Ø25 mm hole | Stationary board; ring of parts around the motor hole. |
| **Enclosure shell** | Ø 95 mm OD × ~50 mm tall, ≥2 mm wall | The pot that holds everything. |
| **Top lid** | Ø 95 mm; holds motor pocket + TX coil recess + dome groove | The single most important printed part (the shared datum). |
| **Motor pocket** | Ø 25.0 mm bore; **motor face registers flush with the lid top** (body hangs below in a boss) | Clearance fit + grub screws. Flush-at-top is what makes all 6 mm of shaft usable. |
| **Dome** | cast-acrylic tube, 75–80 mm ID × 2–3 mm wall × 130 mm | Buy it, don't print it (§6A.7). |

### 6A.3 — The vertical stack (heights) and the (now measured) shaft budget

Measure from the **top face of the lid = height 0**. Going up:

| Height | What's there | Set by |
|---|---|---|
| 0 mm | Lid top / motor face / TX coil top (all flush) | datum |
| +1.2 mm | RX coil face / disc underside | the **air gap** — set by the hub's disc-seat shoulder |
| +1.2 → ~4 mm | Rotor disc + parts thickness | board + RX module |
| ~+8 mm | Bottom edge of the blade | clearance above the disc's parts |
| +8 → +108 mm | The blade (100 mm) | image height |
| +130 mm | Top of the dome | ~22 mm clear above the blade |

**`S_shaft` — measured = 6 mm long × 2 mm dia (RESOLVED).** This is short, so every millimetre is spent on purpose. Two design moves make 6 mm enough:

1. **Motor face flush with the lid top.** The motor body is longer than the lid is thick, so the motor hangs *below* the lid inside a printed boss, and only its front face registers at the lid's top plane. That way none of the 6 mm is wasted passing up through plastic — all 6 mm sticks up above the lid top.
2. **Tighter air gap + low disc seat.** Budget: ~1.2 mm air gap (Qi is happy at 1–2 mm) + ~0.3 mm clearance, leaving **~5 mm of shaft gripped inside the hub.** The disc seats on a shoulder **low** on the hub (not on a top flange), so the heavy parts sit close to the motor's own bearing — which also keeps wobble down.

**The new #1 risk:** a 2 mm shaft is thin, and 1800 RPM = 30 Hz is close to where a thin overhung shaft can resonate (wobble). De-risk it by **(a)** keeping the rotor light, **(b)** seating the disc low (done in the hub design), **(c)** balancing well (§6A.6), and **(d)** being willing to run at 1500 or 2000 RPM to dodge a resonance. **Clean upgrade if wobble persists:** swap to an RF-310 (or N20-class) variant with a **≥10 mm × ≥2.3 mm shaft** — many are sold with a "long shaft" option for about the same price. Tell me if you want to source one and I'll relax the budget back to the roomy version (it only makes things easier).

### 6A.4 — The 3D-printed parts (4 required, 2 optional) with dimensions

**Print settings for ALL parts (explained):**
- **Material: PETG.** (Not PLA — PLA goes soft with the warmth near a motor and can sag. PETG stays stiff and is tougher.)
- **Layer height: 0.2 mm** for the housing parts, **0.15 mm** for the hub (finer = stronger, smoother bore). *(Layer height = the thickness of each printed slice; smaller is finer and stronger but slower.)*
- **Walls / perimeters: 4** (≈1.6 mm of solid outer shell). *(Walls = solid outlines around each layer; more walls = much stronger part. mitxela's holder cracked because it had too few/thin walls.)*
- **Infill: 40%** for the housing, **100%** for the hub and counterweight cradle. *(Infill = the honeycomb fill inside; structural spinning parts want it solid.)*
- **Heat-set inserts:** wherever a screw threads into plastic, the model has a slightly-undersized hole; you melt a **brass insert** in with a soldering iron, then screw into brass. Far stronger than threading bare plastic.

Tell your print service: "PETG, 4 perimeters, 0.2 mm layers (0.15 for the small hub), 40% infill (100% on the two small solid parts), no supports needed if oriented as noted."

---

**PART 1 — Top lid** *(the critical datum part; print this most carefully)*
The flat disc that caps the base and carries the motor and TX coil. Because the motor pocket and the coil recess are on the **same printed part**, they automatically share a center → the motor and coil end up concentric without fussy assembly.

| Feature | Dimension | Note |
|---|---|---|
| Outer disc | Ø 95 mm × 4 mm thick | Sits on top of the shell. |
| Motor mount boss (centered) | Ø 25.0 mm bore in a boss hanging **below** the lid, length ≈ motor body | Motor body drops up into it from below; **front face registers flush with the lid top.** Clearance fit. |
| Face-register shoulder | a 1 mm step at the **top** of the boss (the lid-top plane) | The motor's front face seats here → repeatable, and all 6 mm of shaft ends up above the lid. |
| Grub-screw holes | 2 × M3, radial through the boss wall, 90° apart | Lock the motor; uses heat-set inserts. |
| Shaft clearance hole | Ø 4 mm through the center | Shaft (Ø2 mm) passes up through here with room to spare. |
| TX coil recess | circular pocket, Ø = (coil OD + 1 mm), depth = coil thickness | So the coil sits **flush** with the lid top. |
| Dome groove | a ring channel, ~3 mm wide × 3 mm deep, diameter matched to your dome's OD | The acrylic tube drops into this and is held. |
| Mounting bosses | 3 × M2.5 standoffs to bolt the base PCB underneath | |

Print orientation: lid flat on the bed, coil-recess side **up**.

---

**PART 2 — Enclosure shell** *(the pot)*

| Feature | Dimension | Note |
|---|---|---|
| Outer wall | Ø 95 mm OD, **2.5 mm wall**, ~50 mm tall | Holds the base PCB and motor body. |
| Open top | lid drops on, retained by 3 × M2.5 screws | |
| USB-C cutout | rectangular slot in the sidewall at the connector position | Matches the base PCB's USB-C placement. |
| Bottom | closed, with 3–4 rubber feet recesses + a few vent slots | Vents let motor warmth escape. |
| Wall bosses | 3 × M2.5 for the lid screws | heat-set inserts. |

Print orientation: open end up (no supports needed).

---

**PART 3 — Rotor hub** *(small, solid, most important for safety)* — full detail in §6A.5.

| Feature | Dimension | Note |
|---|---|---|
| Body | Ø 10 mm × ~6 mm tall | A short solid cylinder — height ≈ the 6 mm shaft so it grips the full length. |
| Shaft bore | **Ø 2.1 mm** (0.1 mm over the 2 mm shaft) | Slight clearance so it slides on; the collet clamp closes the gap. A printed Ø2.0 hole comes out undersized and won't fit. |
| Split slot | a saw-cut-style gap from the bore to the outside | Lets the collet squeeze shut. |
| Clamp screw | 1 × M2 across the slot, into a brass insert | Tightening it grips the shaft all around. |
| Set-screw hole | 1 × M2 radial, lands on the shaft flat | Backup anti-slip; into a brass insert. |
| Disc-seat shoulder | a Ø 12 mm step ~1.2 mm up from the hub bottom | The rotor disc seats **low** here (not on top) so the air gap stays ~1.2 mm and the mass sits near the motor bearing. |
| Disc retainer | 2 × M2 brass inserts in the shoulder face | Two short bolts up through the disc into these pin it to the shoulder (plus a CA bond). The disc has a Ø10 mm center hole that slips over the hub body. |

Print orientation: standing up (bore vertical), 0.15 mm layers, 100% infill.

---

**PART 4 — Counterweight cradle** *(balances the one-sided blade)*

| Feature | Dimension | Note |
|---|---|---|
| Body | a small pocket/clip on the disc rim **opposite the blade** | Holds metal weight at ~r = 17 mm. |
| Capacity | room for ~10–15 g of steel (e.g. a stack of M3/M4 nuts or washers) | You add/remove washers to tune. |

You can also just bolt a stack of steel washers to a disc mounting hole opposite the blade — the cradle is optional polish.

---

**OPTIONAL PART 5 — Dome top cap:** a printed disc, OD = dome OD, that closes the open top of the acrylic tube (looks finished, keeps dust out). Friction-fit lip into the tube ID.

**OPTIONAL PART 6 — IR sensor shroud:** a tiny tube (Ø6 mm OD × Ø3 mm bore × 5 mm tall) that sits over the base's TCRT5000 so room light / sunlight can't false-trigger it (addresses the LOW risk in §11).

### 6A.5 — The rotor hub, step by step (where amateur POV builds fail)

The hub is the one part that, if it slips or cracks, throws the rotor and ruins a board. mitxela's equivalent part cracked twice from thin walls — ours is deliberately chunky.

1. **File a flat on the shaft.** With the motor shaft sticking up, gently file (or Dremel) a shallow flat spot **~0.2 mm deep along ~4 mm** of the shaft (leave ~1 mm near the motor face). *(A "flat" is just a sanded-flat patch on the round rod.)* Keep it shallow — the shaft is only 2 mm thick, so a deep flat would weaken it, and the collet does most of the gripping anyway. Without any flat, the set screw sits on a curved surface and the rotor slips the instant the motor jerks at startup, and your image drifts.
2. **Melt in the brass inserts** (clamp, set-screw, and the 2 disc-shoulder inserts) with a soldering iron — push them in straight, let cool.
3. **Slide the hub onto the shaft** all the way down (hub bottom ~0.3–0.5 mm above the TX coil, not touching it). With the full 6 mm shaft inside, the disc-seat shoulder lands ~1.2 mm above the lid — that's your air gap, set automatically by the hub geometry.
4. **Tighten the M2 collet clamp screw** — this squeezes the split body so it grips all the way around the shaft (much better than one point).
5. **Tighten the M2 set screw onto the filed flat.**
6. **Loctite 243 on the set screw** after the final balance. *(Loctite 243 is a blue thread-locking glue that stops screws vibrating loose — essential at 1800 RPM.)*
7. **Bond the rotor disc** to the shoulder: slip the disc's Ø10 mm center hole over the hub, rest it on the shoulder, and fix with a thin smear of cyanoacrylate (super-glue) **plus** the two M2 bolts into the shoulder inserts. Glue alone can let go; the bolts are the safety.

### 6A.6 — Balancing for a first-timer (only a multimeter + your phone)

A one-sided blade is heavy on one side, so balancing has two parts: **(a)** add a counterweight to cancel the big one-sided mass, then **(b)** fine-trim the leftover wobble.

**Step A — rough static balance, off the motor (no power):**
1. Push a straight 2 mm rod (a drill bit shank works) through the disc's center hole so the rod sticks out both sides.
2. Rest the two rod ends on two level, hard edges (two steel rulers stood on edge, or two razor blades) so the rotor can rotate freely like a rotisserie. *(This is "knife-edge balancing" — gravity pulls the heavy side down.)*
3. The blade side will roll to the bottom. Add steel washers to the counterweight cradle (opposite side) until the rotor **stays put at any angle** you leave it. That means the two sides balance. Start around 10 g and adjust.

**Step B — fine dynamic trim, on the machine (powered, dome ON):**
1. Bolt the base to something heavy (a thick book, a slab). Lay your **Pixel 8 flat** on the base.
2. Run the free app **Physics Toolbox Sensor Suite** → Accelerometer (it shows a live vibration graph, and an FFT/spectrum view). *(FFT just means "how much shaking at each frequency.")*
3. Spin up in steps: **300 → 600 → 1000 → 1800 RPM.** Watch the peak at **30 Hz** (that's once-per-turn wobble).
4. Add a tiny drop of solder to one of the blade-tip trim pads, re-run. If the 30 Hz peak **drops**, you added on the right side; if it **grows**, the other side. Repeat until the peak is buried in the noise.
5. **Pass test:** 30 Hz vibration small (< ~0.05 g), no bearing whine, and a long-exposure photo of a single lit vertical line comes out as a clean line, not a fuzzy band.

> **Safety:** never spin above ~300 RPM without the dome on. The energy here is low (the blade tip moves ~6 m/s), but a loose solder blob or screw is still an eye risk. The dome is also your finger guard.

### 6A.7 — The acrylic dome (buy it — don't fabricate it)

**Buy a ready-made clear cast-acrylic tube.** Trying to roll/bend your own gives a hazy, out-of-round shield — wrong for something that spins. Cast (not extruded) acrylic is clearer and cuts squarer.

- **Size:** ID **75–80 mm**, wall **2–3 mm**, length **130 mm**. (80 mm ID is a common stock size and is fine — it just makes the base ~Ø95 mm, which we've already allowed.)
- **Material call:** plain acrylic is enough here — the spinning radius is small (32 mm) so a flung LED carries very little energy. (Polycarbonate is tougher but hazier/pricier; only worth it if you later push the speed up.)
- **Where (Bangalore):** acrylic tube is a common decorative/signage item. Local acrylic fabricators around SP Road will cut a tube to length; or order online (IndiaMART / Amazon, search "acrylic tube 75 mm ID" or "80 mm clear acrylic pipe"). Ask for one square-cut, deburred end.
- **Mounting:** the squared end drops into the **dome groove** in the lid (Part 1). Add three small dabs of clear silicone if you want it captive but removable.

### 6A.8 — Assembly order (do it in this sequence)

1. Print all parts; melt in the heat-set inserts.
2. Fit the motor into the lid pocket; lock with the two grub screws (+ a dab of epoxy).
3. Drop the TX coil into its recess (flush); route its leads to the base PCB.
4. Bolt the base PCB under the lid; fit the lid+motor into the shell.
5. File the shaft flat; slide the **hub** fully onto the 6 mm shaft and clamp — the shoulder sets the ~1.2 mm coil gap automatically.
6. Bond the **rotor disc** (with its Qi RX module centered, IR sensor, ESP32) to the hub shoulder.
7. Solder the **blade** to the disc at 90° (right-angle header or castellated joint — 4 wires: 5 V, GND, MOSI, SCK).
8. Knife-edge **static balance** (Step A) → add counterweight.
9. Fit the **dome**.
10. Power up; **dynamic balance** (Step B); then bring up firmware.

### 6A.9 — The 90° board-to-board joint (blade ↔ disc)

The blade stands up from the disc at a right angle. Two easy ways:
- **Right-angle pin header:** a 1×4 (or 1×5) header soldered flat on the disc and into the blade's bottom edge — mechanically strong and removable. Signals: **5 V, GND, SPI-MOSI, SPI-SCK** (add a 5th pin = spare/GND for rigidity).
- **Castellated edge:** half-holes along the blade's bottom edge that solder onto matching pads on the disc (like an ESP module solders down). Cleaner, permanent.
Use the header for the first build (reworkable); switch to castellated once proven.

### 6A.10 — Electrical fixes to fold into the schematic (so the boards are build-ready)

These were validated this session; put them in the KiCad schematic now:

| Tag | Change | Why |
|---|---|---|
| Power | **Qi RX module + Qi TX module (matched pair, Option A)** | A real Qi transmitter needs the receiver's handshake; a bare coil + MB6S bridge won't power up. The module gives a clean, multimeter-verifiable 5 V. |
| E1 | Motor flyback diode 1N4148W → **SS34 (3 A Schottky)** | 1N4148W (0.3 A) can't carry motor inrush (1–2 A); it would fail. |
| E2 | Rotor 3.3 V from a small **buck** (TLV62569/MP2161), not the RT9013 LDO | An LDO dropping 5→3.3 V at the ESP32's 0.4 A wastes 0.68 W as heat and burns scarce inductive-link power. |
| E3 | Add **LM393 comparator + trim pot** on the TCRT5000 output | The STM32 firmware expects a clean digital edge; the raw sensor is analog. |
| E4 | Add a small comparator (TLV7011) on the rotor IR sensor | ESP32 has no software-enable Schmitt trigger; square the pulse externally for jitter-free sync. |
| E5 | Base IR beacon: **39 Ω, 0.5 W** series resistor; place beacon at **r = 15 mm** | Limits the 100 mA LED; the 15 mm radius must match the rotor's IR window or sync never lines up. |
| E6 | Add a **rotor programming header** (UART/USB + EN/IO0 auto-reset) on the disc | Otherwise you can't flash the ESP32 once it's on the spinning assembly. |
| E7 | USB-C: note "needs a real **5 V/3 A** source" (good phone charger or bench 5 V) | The 5.1 kΩ CC pulldowns can't negotiate current; a 0.9 A laptop port browns out. |
| E9 | Rotor bulk cap **2200–3300 µF** low-ESR | Buffers the ~7 W column-update peaks the 5 W link can't deliver instantly; lets you push brightness past 25% on transients. |

---

## 7. PCB design notes

### Rotor PCB

- **Stack-up**: 2-layer, 1 oz copper, FR-4, 1.6 mm standard JLC.
- **SPI chain**: 144 APA102C in a single daisy-chain, row-major order. MOSI + SCK from ESP32-S3 to LED[0] DI/CI → LED[0] DO/CO to LED[1] → repeat. No pull-ups needed.
- **Power plane**: 5 V pour on the front face (under and around the LED strip), GND pour on back face. Vias stitch the two planes with < 5 mm spacing along the LED column. Minimizes ground loop area and supply inductance.
- **Decoupling**: 100 nF 0402 every 6th LED on the 5 V rail. 10 µF bulk near rectifier output and near ESP32 rails. 1000 µF electrolytic near the RX coil output.
- **DRC rule**: custom rule flagging any copper within 2 mm of the Ø 2.2 mm center hole. Vibration stress concentrates at the hole boundary — traces crack there first.
- **LED orientation**: all 144 LEDs oriented identically (pin 1 UP, consistent). Verify pin 1 marker convention against APA102C-2020 datasheet.
- **ESP32-S3 placement**: centered on rotation axis, back face. Keep antenna cutout toward one blade edge.
- **Phototransistor**: TEFT4300 mounted on back face underside, collector facing down, directly over the Ø 3 mm IR window in the PCB.
- **Power routing**: 5 V and GND as wide pours on separate layers. At 500–700 mA across 100 mm of board length, thin traces cause measurable drop. Target ≤ 0.1 V drop at max current. At 35 µm copper, a 2 mm-wide trace has ~15 mΩ/cm → across 8.5 cm = ~130 mΩ → ~90 mV drop at 700 mA. Widen to 3 mm or parallel both layers on the 5 V pour.

### Base PCB

- **Stack-up**: 2-layer, 1 oz copper, FR-4, 1.6 mm. Ø 78 mm disk.
- **Motor cutout**: central Ø 25 mm circular cutout accommodates the motor pocket in the enclosure. All components ring around this cutout.
- **TX coil keepout**: 2 mm radial keepout around the TX coil footprint. No copper traces underneath.
- **MOSFET thermal**: the AO3400 motor MOSFET dissipates 200–400 mW at 1800 RPM. Give it a 10 × 10 mm copper pour on the drain pad with thermal vias.
- **USB-C**: place at board edge with a matching cutout in the enclosure sidewall. CC1 + CC2 with 5.1 kΩ to GND (UFP, USB 2.0 only).
- **SWD header**: Samtec FTSH 2×5 0.05" pitch at accessible edge.
- **Star ground**: separate analog ground (TCRT5000 output, STM32 analog ref) from power ground (motor, TX coil driver). Join at a single star point near the USB-C GND pin.

---

## 8. Firmware

Two completely independent codebases. No shared code, no shared build system. Each MCU communicates only through the IR optical pulse.

### Base firmware — STM32G031

**Language:** C, bare-metal STM32Cube HAL (or libopencm3). No RTOS. Interrupt-driven. Target binary < 16 KB.

The PI loop runs **inside the IR EXTI ISR**. This is intentional: the natural control rate equals the mechanical sample rate (one update per revolution = 30 Hz at 1800 RPM), which is plenty fast for a motor with ~100 ms mechanical time constant.

```c
// base/Core/Src/main.c — structure overview

// ─── Hardware map ───
// PA6  — TIM1_CH1 PWM output to motor MOSFET gate
// PA1  — EXTI1 input from TCRT5000 (rising edge = reflector tab passed)
// PB6  — USART1 TX (debug)
// PA13/PA14 — SWD

// ─── Globals ───
volatile uint32_t last_ir_tick = 0;
volatile uint32_t period_ticks = 0;
volatile float    rpm          = 0;
volatile float    pwm_duty     = 0.30f;  // start at 30%, ramp up

static const float RPM_SETPOINT = 1800.0f;
static const float KP           = 0.00015f;
static const float KI           = 0.00002f;
static float integral_err       = 0;

// ─── ISR: fires on every IR reflector pulse ───
void EXTI0_1_IRQHandler(void) {
    if (EXTI->RPR1 & EXTI_RPR1_RPIF1) {
        uint32_t now = TIM2->CNT;
        period_ticks = now - last_ir_tick;
        last_ir_tick = now;

        rpm = 60.0f * TIM2_HZ / (float)period_ticks;

        float err = RPM_SETPOINT - rpm;
        integral_err += err;
        if (integral_err >  10000) integral_err =  10000;
        if (integral_err < -10000) integral_err = -10000;

        pwm_duty += KP * err + KI * integral_err;
        if (pwm_duty > 0.95f) pwm_duty = 0.95f;
        if (pwm_duty < 0.10f) pwm_duty = 0.10f;

        TIM1->CCR1 = (uint32_t)(pwm_duty * TIM1->ARR);

        EXTI->RPR1 = EXTI_RPR1_RPIF1;  // clear flag
    }
}

int main(void) {
    hal_init();            // clocks at 64 MHz
    gpio_init();
    tim1_pwm_init(20000);  // 20 kHz PWM, above audible
    tim2_counter_init();   // free-running @ 1 MHz for period measurement
    exti_init_pa1();
    uart_init(115200);

    // Soft-start: ramp PWM from 0 → 30% over 2 s before closing the PI loop
    soft_start_motor();

    while (1) {
        if (ticks_elapsed(500)) {
            uart_printf("RPM=%.1f DUTY=%.2f\r\n", rpm, pwm_duty);
        }
        IWDG_Kick();
        __WFI();  // sleep until next interrupt
    }
}
```

**PID tuning starting point**: Start P-only (KI = 0) during bring-up. Get the motor to hunt around setpoint, then add KI to eliminate steady-state error. The motor mechanical time constant is ~100 ms — a PID with 30 Hz update rate is more than fast enough.

### Rotor firmware — ESP32-S3

**Language:** C++ on ESP-IDF v5.x. Dual-core, FreeRTOS. Core 1 reserved for timing-critical ISRs and SPI DMA. Core 0 runs render + WiFi tasks.

```cpp
// rotor/main/rotor.cpp — structure overview

// ─── Hardware map ───
// GPIO11 — SPI MOSI (to APA102 DI)
// GPIO12 — SPI SCK  (to APA102 CI)
// GPIO3  — IR phototransistor input (GPIO interrupt)
// GPIO2  — status LED (optional)

constexpr int COLS_ANGULAR = 60;   // angular slices per revolution (start here; can push to 120)
constexpr int ROWS         = 12;   // vertical LED rows (physical matrix)

// framebuffer[angular_slice][row] = APA102 4-byte frame
uint8_t framebuffer[COLS_ANGULAR][ROWS][4];  // ~2.9 KB, fits in DRAM

volatile uint32_t t_last_sync_us = 0;
volatile uint32_t t_period_us    = 33333;  // 1800 RPM = 33.3 ms/rev
volatile int      current_col    = 0;
SemaphoreHandle_t fb_mutex;

// ─── ISR: IR sync pulse (Core 1) ───
void IRAM_ATTR ir_sync_isr() {
    uint32_t now  = esp_timer_get_time();
    t_period_us   = now - t_last_sync_us;
    t_last_sync_us = now;
    current_col   = 0;
    // Reload column-advance timer based on measured revolution period
    column_timer_set_interval(t_period_us / COLS_ANGULAR);
}

// ─── ISR: column-advance timer (Core 1) ───
void IRAM_ATTR column_tick_isr() {
    // APA102 protocol: start frame (32b 0x00) + N LED frames + end frame (32b 0xFF)
    spi_dma_burst(&framebuffer[current_col][0][0], ROWS * 4);
    current_col++;
    if (current_col >= COLS_ANGULAR) current_col = 0;
}

// ─── Task: render (Core 0) ───
void render_task(void* arg) {
    while (1) {
        Shape* s = active_shape;
        if (xSemaphoreTake(fb_mutex, portMAX_DELAY) == pdTRUE) {
            for (int col = 0; col < COLS_ANGULAR; col++) {
                float theta = 2.0f * M_PI * col / COLS_ANGULAR;
                for (int row = 0; row < ROWS; row++) {
                    float y = (float)row / (ROWS - 1) - 0.5f;  // -0.5 .. +0.5
                    RGB c = s->sample(theta, y);
                    apa102_write(framebuffer[col][row], c.r, c.g, c.b, GLOBAL_BRIGHTNESS);
                }
            }
            xSemaphoreGive(fb_mutex);
        }
        vTaskDelay(pdMS_TO_TICKS(33));  // ~30 Hz render update
    }
}

// ─── Task: WiFi server (Core 0) ───
void wifi_task(void* arg) {
    // ESPAsyncWebServer, POST /shape → changes active_shape pointer atomically
    // Never touches framebuffer directly
}

extern "C" void app_main() {
    fb_mutex = xSemaphoreCreateMutex();

    spi_init_dma();
    gpio_attach_interrupt(IR_PIN, ir_sync_isr, RISING);
    column_timer_init(column_tick_isr);

    xTaskCreatePinnedToCore(render_task, "render", 8192, NULL, 5, NULL, 0);
    xTaskCreatePinnedToCore(wifi_task,   "wifi",   8192, NULL, 4, NULL, 0);
    // Core 1 is left free — only ISRs run there
}
```

**Notes:**
- Enable Schmitt trigger on the ESP32-S3 IR input GPIO. Without it, a noisy IR signal causes double-triggers and image jitter.
- `IRAM_ATTR` on both ISRs is non-negotiable. Without it, the ISR may execute from flash, adding 100+ µs latency during cache miss.
- Start with `COLS_ANGULAR = 60` (6°/slice). Once sync is stable, push to 120.
- The `fb_mutex` prevents the render task from writing a column while the ISR is reading it. The ISR takes the mutex only briefly during the SPI burst — keep the critical section short.

### Shape system

Each shape implements:

```cpp
// rotor/main/shapes.h
struct RGB { uint8_t r, g, b; };

class Shape {
public:
    virtual RGB sample(float theta, float y) = 0;
};

class Sphere : public Shape {
    float R = 0.4f;
public:
    RGB sample(float theta, float y) override {
        // In a true volumetric display, 'r' would vary per LED column position.
        // For a blade display, r is fixed per LED (distance from axis),
        // so 'sample' mainly gates on theta and y to form the shape boundary.
        if (y*y < R*R - 0.04f) return { 200, 100, 40 };
        return { 0, 0, 0 };
    }
};

class Helix : public Shape {
    float pitch = 2.0f;
public:
    RGB sample(float theta, float y) override {
        float phase = fmodf(pitch * theta / (2 * M_PI) + y + 0.5f, 1.0f);
        if (phase < 0.12f) return { 0, 200, 100 };
        return { 0, 0, 0 };
    }
};

// Text, Torus, Lissajous, RGBChecker, Cube — all follow the same interface.
// WiFi endpoint swaps active_shape pointer atomically (no lock needed for pointer swap on ESP32).
```

MkI shapes to implement, in order of difficulty: RGB checker → stationary vertical line → Sphere → Helix → Torus → text.

---

## 9. Dev environment setup (Arch)

### ESP-IDF (rotor firmware)

```bash
yay -S esp-idf
source /opt/esp-idf/export.sh  # add to .bashrc or a project shell script

# Set target and generate compile_commands.json for clangd
idf.py set-target esp32s3

# Build and flash
idf.py -p /dev/ttyUSB0 flash monitor

# Serial port access on Arch
sudo usermod -aG uucp $USER
```

### STM32 toolchain (base firmware)

```bash
sudo pacman -S arm-none-eabi-gcc openocd
yay -S stm32cubemx

# Flash via OpenOCD + ST-Link V2
openocd -f interface/stlink.cfg \
        -f target/stm32g0x.cfg \
        -c "program build/main.elf verify reset exit"
```

Use STM32CubeMX to generate the peripheral init `.ioc` file, then a CMake build.

### KiCad 8 (PCB)

```bash
sudo pacman -S kicad kicad-library
```

Add these footprint libraries:
- **Espressif KiCad Library** (github.com/espressif/kicad-libraries) — ESP32-S3-MINI-1 module footprint
- ICM-42688-P is in the standard KiCad library (if adding IMU later)
- APA102C-2020 footprint — create manually or grab from SnapEDA

Order from JLCPCB 2-layer standard process. Under ₹800 for 5 boards each.

### FreeCAD 1.0 (enclosure)

```bash
sudo pacman -S freecad
```

Parameterize key dims: motor pocket diameter, PCB slot width, USB-C cutout, dome recess. **Print motor pocket alone as a test print first** to verify press-fit before committing to the full base geometry.

---

## 10. 3-week build roadmap

### Week 1 — Schematic & procure

PCB lead time is the critical path. Get the order in by Day 6.

| Day | Phase | Detail |
|---|---|---|
| D01 | Parts order | Motor, bearings, Würth/Adafruit coil pair, 170× APA102C-2020, ESP32-S3-MINI-1, STM32G031, TCRT5000, TSAL6200, TEFT4300, passives. LCSC + Robu.in. 3–5 day domestic shipping. |
| D02 | Rotor schematic | ESP32-S3, 12×12 APA102C chain, RX coil + rectifier + LDO, phototransistor circuit, decoupling. KiCad 8. |
| D03 | Base schematic | STM32G031, motor MOSFET + flyback, TX coil driver (Qi module path), TCRT5000 circuit, IR LED circuit, USB-C + buck, SWD header. |
| D04–05 | Rotor layout | 15×100 mm blade. Placement for balance (LEDs front, ESP32 back-center, coil near shaft). Power pour front, GND back. Stitch vias. DRC + ERC clean. |
| D06 | Base layout | Ø 78 mm disk, center motor cutout, components ringed around. Thermal relief on MOSFET. USB-C at edge. Fire both boards to JLCPCB in same order. |
| D07 | Mechanical CAD | FreeCAD: enclosure, top lid, motor pocket, rotor hub, dome retainer. Print immediately — 5-day overlap with PCB lead time. |

### Week 2 — Build & bring-up

PCBs expected D10–11 from JLC to Bangalore.

| Day | Phase | Detail |
|---|---|---|
| D08–10 | 3D print + firmware skeletons | Print enclosure, hub, lid. Write base firmware skeleton (PWM + IR EXTI + PID scaffolding). Write rotor firmware skeleton (SPI DMA + column timer). Test rotor firmware on devkit with 12 LEDs manually wired. |
| D11 | Rotor bring-up (static) | Solder rotor PCB. Power from bench supply via flying leads to 5 V rail (bypass inductive). Run APA102 test patterns: RGB walk, solid colors, per-column activation. Verify all 144 LEDs. |
| D12 | Base bring-up (static) | Solder base PCB. Program STM32G031 via SWD. Verify PWM output on scope. Verify TCRT5000 detection with a reflector held over it by hand. Inductive link bench test: measure DC output on secondary side under load. |
| D13 | Mechanical assembly | Mount motor in enclosure, press-fit bearings, install shaft, glue rotor hub, mount rotor PCB. Install TX coil in top lid. Verify coil-to-coil gap is 1.5 mm with rotor installed. |
| D14 | Static balance | Spin rotor by hand with power off. Observe wobble. Add trim solder to tip pads until wobble is imperceptible. Do not exceed 300 RPM without dome. |

### Week 3 — Integrate & ship

| Day | Phase | Detail |
|---|---|---|
| D15 | RPM ramp | Dome installed. Power from inductive link only. Open-loop PWM ramp: 20% → 40% → 60% → 80%. Watch for rotor rail droop on scope. Confirm TCRT5000 fires 1× per revolution. |
| D16 | Motor PID close loop | Enable PID. Tune KP, KI until 1800 RPM setpoint holds ±1% for 5 minutes. Log over UART. |
| D17 | Rotor sync lock | Verify ESP32 IR interrupt fires once per revolution. Column timer fires COLS_ANGULAR × 30 Hz. Display a single stationary vertical line — should hang in space motionless. |
| D18–19 | Shapes | Implement Sphere, Helix, Torus, Cube. Then text rendering ("HELLO" at one angular position). Then RGB checker, Lissajous. Iterate brightness and contrast. |
| D20 | WiFi + polish | ESPAsyncWebServer `POST /shape` endpoint. Laptop → JSON → active shape switches. Reduce vibration with additional trim if needed. |
| D21 | Ship | Long-exposure + slow-mo video. Hero photo. Publish gerbers, STLs, firmware binaries. Update README with build guide link and hero shot. |

---

## 11. Risk register

| Priority | Risk | Mitigation |
|---|---|---|
| **CRIT** | **Balance is the #1 project killer.** An unbalanced rotor at 1800 RPM damages bearings and is a safety hazard. | Budget real time for iterative static balancing with trim solder. Test every speed step: 300 → 600 → 1000 → 1800 RPM, dome on. |
| **HIGH** | **Inductive power is tight.** Qi 5 W coils deliver ~3.5 W at 2 mm gap in practice. | Firmware brightness cap (25%) is mandatory. Measure rotor rail on scope during bring-up under full display load. |
| **HIGH** | **3-week timeline assumes PCBs land D10–11.** JLC to Bangalore can slip to D13. | Bench-wired rotor prototype using devkit + 12 hand-wired LEDs ready as fallback from D08. |
| **MED** | **Motor shaft-to-hub slip.** Set screw without a filed flat slips at startup torque; IR sync drifts. | File a proper flat on the shaft before installation. Loctite 243 on set screw. |
| **MED** | **Rotor sync jitter.** ESP32 IR interrupt latency > 50 µs shears the image visibly. | Pin ISR to Core 1 with `IRAM_ATTR`. Keep ISR under 10 µs. Enable Schmitt trigger on input GPIO. |
| **MED** | **APA102C global brightness cap omitted.** 144 LEDs at full white = 2.88 A — no inductive link will supply this. | 25% cap enforced unconditionally in `apa102_write()`. Do not make it configurable in MkI. |
| **LOW** | **TCRT5000 ambient light sensitivity.** Direct sunlight or room IR can false-trigger. | Shroud the sensor in a short opaque tube pointing up, or use a 940 nm bandpass filter film. |

---

## 12. Definition of done

- Stable 1800 ±20 RPM for 30 minutes continuous. PID locked. No bearing whine.
- All 144 APA102C LEDs driven. Global brightness cap enforced.
- IR sync locked: ESP32 column counter resets every revolution, single vertical line hangs motionless in space.
- At least 4 shapes implemented and switchable over WiFi: Sphere, Helix, text, RGB pattern.
- Inductive link delivers rotor rail ≥ 4.7 V under full display load.
- Dome installed during all spin tests above 300 RPM.
- Public README with hero photo, demo video (long-exposure + slow-mo), BOM, gerbers, STLs, firmware binaries.

---

## 13. MkII ideas (not committed)

- 3000 RPM operation (mechanical balance permitting)
- Larger blade: 16 × 16 matrix
- Multi-blade configurations
- Battery-powered version (LP803450 + BQ25895 charger, TPS61023 boost for inductive TX)
- IMU on rotor (ICM-42688-P) for tilt-corrected rendering and imbalance diagnostics
- Fluid simulation rendering (Navier-Stokes on 12×12 grid, Jos Stam method)
- Custom Class-E driver replacing the Qi TX module
- Voxel file format + offline rendering pipeline
