# Analog Drum Machine

An analog synth voice for a drum machine, built from discrete op-amps and transistors. A 3.3 V gate fires a percussive note: a triangle-core VCO, a diode sine shaper, a decay envelope and pitch chirp, a transistor VCA, and a KHN state-variable filter that gives low-pass, band-pass, and high-pass outputs at the same time.

Each stage was hand-calculated, simulated in LTspice, built on a breadboard, and measured with an Analog Discovery 3.

*Team project with Joe Petrarca for ECSE 2010 (Electric Circuits) at RPI, Fall 2026.*

<img src="media/breadboard.jpg" width="420" alt="Breadboard build of the synth voice">

## Block Diagram

<img src="media/block_diagram.png" width="700" alt="Signal path: VCO, KHN filter, output select, VCA, line out">

## Contents

| Folder | Tool | What's inside |
| --- | --- | --- |
| [`01-vco/`](01-vco) | LTspice | Triangle-core VCO and its building-block tests |
<<<<<<< HEAD
| [`02-vca-kick/`](02-vca-kick) | LTspice | Envelopes, transistor VCA, and the full playable voice |
| [`03-schematics/`](03-schematics) | KiCad | KHN filter board and voice board schematics |
| [`media/`](media) | — | Schematics, simulation plots, and bench measurements |
=======
| [`02-vca-kick/`](02-vca-kick) | LTspice | VCA, combined VCO + VCA, and a 909-style bass drum circuit |
| [`03-schematics/`](03-schematics) | KiCad | Voice board and filter board schematics |
>>>>>>> d6a7388e64b4d640b834a808d69b2ea9ec876193

## 1. VCO

An op-amp integrator ramps up and down, and an AD8561 Schmitt trigger flips its direction at each threshold. The control voltage sets the ramp rate, and so the pitch. A diode waveshaper then rounds the triangle into a sine.

<img src="media/vco_sim.png" width="600" alt="Simulated integrator ramp and Schmitt trigger output">

The measured tuning is **5.12 kHz/V** and stays linear across the 0–4 V CV range (hand calc 4.2, sim 4.3 kHz/V).

<img src="media/vco_linearity.png" width="420" alt="Measured frequency vs control voltage">

| File | Description |
| --- | --- |
| `triangle_vco.asc` | Full VCO: integrator, Schmitt trigger, sine shaper, buffer |
| `integrator_test.asc` | Integrator stage on its own |
| `schmitt_trigger_test.asc` | Non-inverting Schmitt trigger on its own |

## 2. Envelopes, VCA, and the Full Voice

A gate edge is differentiated into a ~1 ms trigger. The trigger fires two first-order envelopes: a decay envelope (τ adjustable from 5 to 505 ms) that sets loudness, and a fast pitch envelope (τ ≈ 7.5 ms) that adds the kick-drum chirp. The decay envelope drives a 2N3904 used as a voltage-controlled resistor in an inverting amplifier, which forms the VCA.

<img src="media/omega2_schematic.png" alt="Full LTspice schematic of the playable voice">

| Trigger pulse | Decay envelope |
| --- | --- |
| <img src="media/trigger_pulse.png" width="400"> | <img src="media/decay_envelope.png" width="400"> |

<img src="media/line_out.png" width="600" alt="Simulated percussive note at the line output">

| File | Description |
| --- | --- |
<<<<<<< HEAD
| `909_bass_replica.asc` | Full voice: gate trigger, decay and pitch envelopes, VCO, sine shaper, transistor VCA, 3.5 mm line out |
| `vca_prototype.asc` | Standalone transistor VCA |
| `vco_vca.asc` | VCO feeding the VCA |
=======
| `vca_prototype.asc` | Standalone VCA: `CV` sets the gain on `Vin` |
| `vco_vca.asc` | VCO feeding the VCA |
| `909_bass_replica.asc` | Trigger-driven bass drum circuit modeled on the TR-909 kick |
>>>>>>> d6a7388e64b4d640b834a808d69b2ea9ec876193

## 3. KHN State-Variable Filter

Three op-amps (two integrators and a summer) give HP, BP, and LP outputs at once. A single resistor ratio sets Q without moving f₀:

- f₀ = 1 / (2π · R19 · C2) = **1061 Hz**
- Q = (R21 + R22) / (3 · R22) = **4.33**

| KiCad schematic | Simulated response |
| --- | --- |
| <img src="media/khn_schematic.png" width="400"> | <img src="media/khn_sim_bode.png" width="400"> |

### Measured Bode Plots (Analog Discovery 3)

| Low-pass | Band-pass | High-pass |
| --- | --- | --- |
| <img src="media/bode_lp.png" width="280"> | <img src="media/bode_bp.png" width="280"> | <img src="media/bode_hp.png" width="280"> |

### Simulation vs. Measurement

| Quantity | Hand calc | Simulation | Measured |
| --- | --- | --- | --- |
| f₀ | 1061 Hz | 1059 Hz | 1074 Hz (+1.4%) |
| Q | 4.33 | 4.36 | 3.57 |
| BP peak gain | +12.7 dB | +12.8 dB | +12.4 dB |
| LP / HP rolloff | 40 dB/dec | 40.1 dB/dec | 42.6 / 44.8 dB/dec |
| Phase at f₀ (HP, LP) | −90°, +90° | −90.1°, +89.9° | −91.8°, +92.2° |

| File | Description |
| --- | --- |
| `filter_board.kicad_sch` | KHN filter with LP, BP, and HP outputs |
| `Voice_Board.kicad_sch` | VCO and VCA |
| `BS-1000.kicad_sch` | Top-level project sheet |

<<<<<<< HEAD
## Opening the Files

- **LTspice:** open any `.asc` file. The op-amp, comparator, and MOSFET models (`AD8561`, `OP484`, `ZVN2110A`) sit next to the schematics that use them.
- **KiCad:** open `03-schematics/BS-1000.kicad_pro` (KiCad 10).

## Contributions

- **Darwin DeSilva:** component selection and testing, breadboard build, AD3 Bode sweeps and data extraction, troubleshooting, phasor and complex power analysis.
- **Joe Petrarca:** KHN filter and CV smoother analysis, KiCad schematics and SPICE simulation, integration of the filter with the voice board.

SPICE models from Analog Devices (AD8561, OP484) and Diodes Inc. (ZVN2110A).
=======
## Results

### Breadboard Build

<img src="media/breadboard.jpg" width="600" alt="Breadboard build of the synth voice">

### VCO Output

| Simulation (LTspice) | Measured (oscilloscope) |
| --- | --- |
| <img src="media/vco_sim.png" width="400"> | <img src="media/vco_scope.png" width="400"> |

*Triangle output at CV = X V. Caption: what this shows, e.g. frequency and amplitude.*

### Filter Response

<img src="media/filter_bode.png" width="600" alt="Bode plot of the KHN filter">

*Low-pass / band-pass / high-pass response with cutoff ≈ X Hz.*




## Opening the Files

- **LTspice:** open any `.asc` file. The op-amp and MOSFET models (`AD8561`, `OP484`, `ZVN2110A`) sit next to the schematics that use them.
- **KiCad:** open `03-schematics/BS-1000.kicad_pro` (KiCad 10).
>>>>>>> d6a7388e64b4d640b834a808d69b2ea9ec876193
