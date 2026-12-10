# Analog Drum Machine

An analog synth voice for a drum machine, built from discrete op-amps and transistors. A 3.3 V gate fires a percussive note through a triangle-core VCO, a diode sine shaper, decay and pitch envelopes, a transistor VCA, and a KHN state-variable filter with simultaneous low-pass, band-pass, and high-pass outputs.

Circuits were simulated in LTspice, built on a breadboard, and measured with an Analog Discovery 3.

*Team project with Joe Petrarca, RPI, Fall 2026.*

<img src="media/breadboard.jpg" width="420" alt="Breadboard build of the synth voice">

## Contents

| Folder | What's inside |
| --- | --- |
| [`01-vco/`](01-vco) | LTspice: triangle-core VCO and its building blocks |
| [`02-vca-kick/`](02-vca-kick) | LTspice: envelopes, transistor VCA, and the full playable voice |
| [`03-schematics/`](03-schematics) | KiCad: KHN filter board and voice board schematics |
| [`media/`](media) | Schematics, simulation plots, and bench measurements |

## 1. VCO

An op-amp integrator ramps up and down, and an AD8561 Schmitt trigger flips its direction at each threshold. The control voltage sets the ramp rate, and so the pitch. A diode waveshaper then rounds the triangle into a sine.

<img src="media/vco_sim.png" width="600" alt="Simulated integrator ramp and Schmitt trigger output">

Measured tuning is **5.12 kHz/V**, linear across the 0–4 V control range.

<img src="media/vco_linearity.png" width="420" alt="Measured frequency vs control voltage">

## 2. Envelopes, VCA, and the Full Voice

A gate edge is turned into a ~1 ms trigger pulse. The trigger fires two envelopes: a decay envelope (adjustable from 5 to 505 ms) that sets loudness, and a fast pitch envelope that adds the kick-drum chirp. The decay envelope drives a 2N3904 used as a voltage-controlled resistor in an inverting amplifier, which forms the VCA.

<img src="media/omega2_schematic.png" alt="Full LTspice schematic of the playable voice">

| Trigger pulse | Decay envelope |
| --- | --- |
| <img src="media/trigger_pulse.png" width="400"> | <img src="media/decay_envelope.png" width="400"> |

<img src="media/line_out.png" width="600" alt="Simulated percussive note at the line output">

## 3. KHN State-Variable Filter

Three op-amps (a summer and two integrators) produce HP, BP, and LP outputs at once, centered at about 1 kHz. Q is set by a single resistor ratio without moving the center frequency.

<img src="media/khn_schematic.png" width="500" alt="KiCad schematic of the KHN filter">

### Measured Bode Plots (Analog Discovery 3)

| Low-pass | Band-pass | High-pass |
| --- | --- | --- |
| <img src="media/bode_lp.png" width="280"> | <img src="media/bode_bp.png" width="280"> | <img src="media/bode_hp.png" width="280"> |

## Opening the Files

- **LTspice:** open any `.asc` file. The op-amp, comparator, and MOSFET models (`AD8561`, `OP484`, `ZVN2110A`) sit next to the schematics that use them.
- **KiCad:** open `03-schematics/BS-1000.kicad_pro` (KiCad 10).

## Contributions

- **Darwin DeSilva:** component selection and testing, breadboard build, Bode measurements, troubleshooting.
- **Joe Petrarca:** filter analysis, KiCad schematics and SPICE simulation, filter-to-voice integration.

SPICE models from Analog Devices (AD8561, OP484) and Diodes Inc. (ZVN2110A).
