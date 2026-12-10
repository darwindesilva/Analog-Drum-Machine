# Analog Drum Machine

An analog synth voice designed for a drum machine: a voltage-controlled oscillator (VCO), voltage-controlled amplifier (VCA), and KHN state-variable filter. Circuits were simulated in LTspice, built on a breadboard, and verified with oscilloscope captures and Bode plots. Final schematics are drawn in KiCad.

*Built for ECSE 2010 (Electric Circuits) at RPI.*

<!-- Add a photo of the breadboard here -->

## Contents

| Folder | Tool | What's inside |
| --- | --- | --- |
| [`01-vco/`](01-vco) | LTspice | Triangle-core VCO and its building-block tests |
| [`02-vca-kick/`](02-vca-kick) | LTspice | VCA, combined VCO + VCA, and a 909-style bass drum circuit |
| [`03-schematics/`](03-schematics) | KiCad | Voice board and filter board schematics |

## 01 – VCO

A triangle-core oscillator: an op-amp integrator feeds a Schmitt trigger, which flips the integrator's direction at each threshold. A control voltage (`CV`) sets the integration rate, and so the frequency. The output is waveshaped toward a sine and buffered.

| File | Description |
| --- | --- |
| `triangle_vco.asc` | Full VCO: integrator, Schmitt trigger, waveshaper, AC coupling and buffer |
| `integrator_test.asc` | Integrator stage on its own |
| `schmitt_trigger_test.asc` | Non-inverting Schmitt trigger on its own |

## 02 – VCA and Kick

| File | Description |
| --- | --- |
| `vca_prototype.asc` | Standalone VCA: `CV` sets the gain on `Vin` |
| `vco_vca.asc` | VCO feeding the VCA |
| `909_bass_replica.asc` | Trigger-driven bass drum circuit modeled on the TR-909 kick |

## 03 – KiCad Schematics

| File | Description |
| --- | --- |
| `Voice_Board.kicad_sch` | VCO + VCA on TL074 op-amps, with triangle/square outputs and CV inputs |
| `filter_board.kicad_sch` | KHN state-variable filter (TL074) with low-pass, band-pass, and high-pass outputs |
| `BS-1000.kicad_sch` | Top-level project sheet |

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
