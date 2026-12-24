# 3-Band Analogue Audio Visualiser PCB

**A fully analogue audio visualiser: PCB laid out in KiCad from a supplied schematic, manufactured, then hand-assembled and tested.**

An audio signal is amplified and split into **low**, **mid** and **high** frequency bands by three active op-amp filters. Each band drives its own LED through a transistor, so the LEDs pulse with the bass, vocals and treble. The board makes its own ±12 V supply from an AC input.

![KiCad](https://img.shields.io/badge/EDA-KiCad_9.0-314CB0?style=flat-square)
![Layers](https://img.shields.io/badge/PCB-2_layer,_125_×_85_mm-2EA44F?style=flat-square)
![ERC](https://img.shields.io/badge/ERC-0_errors-success?style=flat-square)
![DRC](https://img.shields.io/badge/DRC-0_violations-success?style=flat-square)

<p align="center">
  <img src="docs/assembled-board.jpg" alt="Assembled audio visualiser PCB" width="720">
</p>

---

## My role

The circuit schematic was supplied as part of a university module. My work was everything after that:

- Entered and checked the schematic in KiCad, then ran the electrical rules check (**0 errors**)
- Designed the **2-layer PCB layout**: component placement, routing, ground fills, mounting holes and test points
- Passed the design rules check (**0 violations**) and generated the manufacturing files
- **Hand-assembled and soldered** the board
- Brought it up stage by stage and demonstrated it working with music

## How it works

```mermaid
flowchart LR
    IN[Audio in<br/>J1] --> AMP[Inverting amplifier<br/>gain 0 to 5×, RV1]
    AMP --> LPF[Low-pass<br/>Sallen-Key]
    AMP --> BPF[Band-pass<br/>multiple feedback]
    AMP --> HPF[High-pass<br/>Sallen-Key]
    LPF --> L1[NPN driver] --> R[Red LED, low]
    BPF --> L2[NPN driver] --> G[Green LED, mid]
    HPF --> L3[NPN driver] --> Y[Yellow LED, high]
    IN --> BUF[Unity buffer] --> TP15[SIGNAL_OUT]
```

| Stage | Circuit | Key values | Response |
|---|---|---|---|
| **Gain adjust** | Inverting amplifier, LM2904 (U5A) | R1 = 10 kΩ, RV1 = 50 kΩ pot | Gain set by the pot: 0 to −5× |
| **Low band** | Unity-gain Sallen-Key low-pass, LM2902 (U1A) | R2 = R3 = 16 kΩ, C3 = C4 = 100 nF | f₀ ≈ 99 Hz (−3 dB ≈ 64 Hz) |
| **Mid band** | Multiple-feedback band-pass, LM2902 (U1B) | R4 = 36 kΩ, R5 = 47 kΩ, R6 = 47 kΩ, C5 = 33 nF, C6 = 10 nF | Centre ≈ 283 Hz, Q ≈ 0.64, gain ≈ 1 (−3 dB ≈ 140 to 580 Hz) |
| **High band** | Unity-gain Sallen-Key high-pass, LM2902 (U1C) | R7 = R8 = 2 kΩ, C7 = C8 = 100 nF | f₀ ≈ 796 Hz (−3 dB ≈ 1.24 kHz) |
| **LED drivers** ×3 | 1N4148 → 4.7 kΩ → 2N3904 low-side switch | 470 Ω collector resistor at +12 V | ≈ 21 mA per LED |
| **Signal buffer** | Voltage follower, LM2904 (U5B) | — | Unloaded copy of the input on TP15 |

> The corner frequencies above are calculated from the component values. They haven't been measured on the board.

<details>
<summary><b>Circuit notes</b></summary>

- **Filter choice:** equal-component Sallen-Key stages give simple, stable 2nd-order low-pass and high-pass filters (Q = 0.5). The band-pass uses a multiple-feedback topology because it needs only one op-amp and has a gain of about 1 at its centre frequency.
- **Driver diode:** the 1N4148 in series with each base blocks the negative half of the filter output, protecting the base-emitter junction from reverse voltage. It also adds about 0.7 V of threshold, so low-level noise doesn't make the LEDs flicker.
- **Spare op-amp:** U1D, the unused fourth op-amp, is wired as a grounded follower so its output doesn't oscillate.
- **Decoupling:** each op-amp package has 100 nF capacitors on both +12 V and −12 V.

</details>

## Power supply

The board takes a **centre-tapped AC input** on J2 (VAC+, GND, VAC−) and produces regulated **±12 V** on board.

| Part | Function |
|---|---|
| **BR1:** DB107 bridge rectifier | Full-wave rectifies both AC rails |
| **C9, C10:** 470 µF | Bulk smoothing |
| **U2:** L7812 / **U4:** L7912 | +12 V and −12 V linear regulators |
| **C11, C12:** 100 µF | Output stabilisation |
| **J3** | ±12 V output header for powering external circuits |
| **D7 + R15 (1 kΩ)** | Power-on indicator, ≈ 10 mA |

## Schematic

![Schematic](docs/schematic.png)

The full PDF is in [`Multi_Tone/Multi_Tone/Multi_Tone_Schematic.pdf`](Multi_Tone/Multi_Tone/Multi_Tone_Schematic.pdf).

## PCB layout

| Layout (red = top copper, blue = bottom copper) | 3D render |
|---|---|
| ![PCB layout](Multi_Tone/Multi_Tone/Multi_TonePCBLayout.png) | ![3D render](Multi_Tone/Multi_Tone/Multi_Tone3D.png) |

- **2-layer board, 125 × 85 mm,** with four mounting holes and a GND fill on both copper layers
- **Easy to assemble by hand:** mostly through-hole parts. Seven resistors use large 2512 surface-mount pads (R9 to R14 in the LED drivers, plus the R16 0 Ω ground link)
- **16 labelled test points** for probing every stage: AC input, both supply rails, the amplified signal (`V_AMP`), each filter output (`OUT_LOW/MID/HIGH`) and each transistor base (`BASE_LOW/MID/HIGH`)
- **Clean design checks:** [`ERC_Clean.png`](Multi_Tone/Multi_Tone/ERC_Clean.png) and [`DRC_Clean.png`](Multi_Tone/Multi_Tone/DRC_Clean.png)

## Bring-up and testing

1. **Power first:** with no signal connected, check +12 V and −12 V at TP4 and TP5, and that the D7 power LED is lit.
2. **Amplifier:** inject a sine wave at J1 and check `V_AMP` (TP7) as you turn RV1.
3. **Filters:** sweep the frequency and watch `OUT_LOW`, `OUT_MID` and `OUT_HIGH` (TP8, TP9, TP13) rise and fall in their bands.
4. **Drivers:** check the transistor base voltages (TP11, TP12, TP14) and confirm each LED switches on.
5. **Music:** connect an audio source and adjust RV1 until the LEDs respond across the full range.

## Bill of materials (summary)

| Category | Parts |
|---|---|
| ICs | LM2902 quad op-amp, LM2904 dual op-amp, L7812, L7912 |
| Semiconductors | DB107 bridge rectifier, 3× 2N3904 NPN transistors, 3× 1N4148 diodes, 4 LEDs |
| Passives | 16 resistors, 1× 50 kΩ trimmer, 10 ceramic capacitors, 4 electrolytic capacitors |
| Connectors | 3 screw terminals (signal in, AC in, ±12 V out), 16 test points |

---

**Mortadha Rupani** · BEng Electronics and Computer Engineering, University of Leeds
