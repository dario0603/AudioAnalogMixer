# Analog Audio Mixer

<p align="left">
  <img src="https://img.shields.io/badge/KiCad-PCB%20Design-314CB0?style=flat&logo=kicad&logoColor=white" alt="KiCad"/>
  <img src="https://img.shields.io/badge/LTspice-Simulation-blue?style=flat" alt="LTspice"/>
  <img src="https://img.shields.io/badge/Status-Ready%20for%20Production-green?style=flat" alt="Ready for Production"/>
  <img src="https://img.shields.io/badge/Testing-Not%20Tested-lightgrey?style=flat" alt="Not Tested"/>
</p>

## Overview

Design and development of a **modular analog audio mixer**, combining circuit simulation and PCB design. The project focuses on audio signal conditioning, equalization, level control, and the integration of multiple input channels into a modular mixer architecture.

The design is divided into two main development areas:

- **LTspice simulations:** individual analog circuit blocks are simulated and evaluated before hardware implementation.
- **KiCad designs:** modular PCB boards are developed to organize the mixer circuitry into functional sections.

The current design includes microphone/line signal conditioning, a three-band equalizer, level and FX-send circuitry, a clipping indicator, and a four-channel mixer board.

The design of the three boards is complete and the production files are generated (see [Production](#production)). The hardware has not been built or tested yet.

## System Architecture

The mixer is organized into modular functional blocks. This approach makes it possible to develop and test each section independently before integrating the complete system.
The input stage provides microphone and line-level signal conditioning. Separate configurations are included for a single microphone/line channel and for two line-level channels, intended for left and right stereo signals.

The signal-conditioning section includes:

- Microphone/line preamplification.
- Three-band tone control.
- Output-level adjustment.
- FX-send circuitry.

### 1. Microphone/Line Preamplifier Circuit

The microphone/line preamplifier circuit provides input signal conditioning and amplification for low-level microphone signals and line-level audio sources. It is designed to adapt different input signal levels to the following stages of the mixer, ensuring proper signal amplification and compatibility with the audio processing circuitry.

The diagram shows the XLR path of the single-channel board. The line path uses the same amplifier, with an input attenuation pad, 22 µF coupling capacitors and 47 kΩ bias resistors.

Each input, balanced (differential) or unbalanced, carries one mono signal. A mono jack plug (TS) can be used on any input: the cold line is then tied to ground by the plug.

The gain potentiometer carries the DC offset of the gain stage, so turning it can produce some crackling, mostly at maximum gain. This is expected and does not affect the signal once the knob stops.

> [!WARNING]
> The +48 V phantom supply is not generated on the boards: it must be supplied externally and kept at 48 V. The +48 V reservoir capacitor (C1) is rated 63 V and the phantom coupling capacitors (C6–C8) 100 V; keep the phantom supply at 48 V.

![Microphone and line amplifier](img/mic-line-amplifier.png)

### 2. Three-Band Equalizer

The three-band equalizer provides independent control over the low-, mid-, and high-frequency portions of the audio spectrum.

The frequency response is evaluated through LTspice AC analysis. Different equalizer settings are compared to investigate how the circuit affects the audio signal across the frequency range.

![Three-band audio equalizer](img/3-band-equalizer.png)

### 3. Mixer Unit

This stage combines the signals processed by the input stages (microphone/line preamplifier and three-band equalizer), summing the individual channels to generate the final audio output. The output is provided in differential mode through two dedicated buffer amplifiers, ensuring proper signal driving capability and output impedance.

![Mixer unit](img/4channmixer.png)

### 4. Clipping Indicator

The clipping indicator monitors the equalizer output (`Equ_out`) through a 12 kΩ / 10 kΩ divider. An LM393 window comparator, referenced by two BZX84C5V1 Zener diodes, trips on both the positive and the negative peak. The comparator discharges C23 (470 nF), which drives an MMBTA14 Darlington. The Darlington lights the LED, and the 3.3 MΩ pull-up resistor keeps it on for about 65 ms after the last peak, so even a single clipped cycle is visible.

![Microphone clipping LED circuit](img/clippingledcircuit.png)

The comparator circuit is simulated separately so that its threshold and hold time can be evaluated independently of the complete mixer.

### 5. Power Supply Rail Splitter

All three boards include the same rail splitter. When a board is powered from a single supply, a 47 kΩ / 47 kΩ divider sets the reference at half the supply voltage. An LM321 op-amp compares the virtual ground with this reference and drives Q11 (BCX56) and Q12 (BCX53) as complementary emitter followers. Feedback is taken from the virtual ground itself, so it stays at mid-supply regardless of the load imbalance. The splitter is enabled by the `SingleSupply` jumper: close it when the system runs from a single supply, so that the splitter turns it into a dual (±) supply. With a dual supply, leave it open.

> [!WARNING]
> All boards share the same ground. With a single supply, close the `SingleSupply` jumper on **one board only** (normally the four-channel mixer) and leave it open on every other board. If two or more splitters are enabled together, each one tries to hold the ground at its own mid-point, and the output transistors drive current against each other and overheat. With a dual supply, every `SingleSupply` jumper must be open.

| Board | Op-amp | Divider | Jumper |
|---|:---:|:---:|:---:|
| Four-channel mixer | U14 | R53/R54 | JP1 |
| Single-channel mic/line | U8 | R60/R61 | JP9 |
| Two-channel line | U10 | R62/R63 | JP9 |

## Simulations

Every simulation exports its traces as LTspice text files (`results/*.txt`). The graphs are generated from those files with [LTspice Universal Plotter](https://github.com/dario0603/LTspiceUniversalPlotter) (`txt_to_graph.py`), which saves them under `results/img` (PNG) and `results/pdf` (PDF).

The preamplifier and equalizer simulations use the component values of the single-channel board. The two-channel board has a fixed-gain line preamplifier and a 10 kΩ feedback resistor in the equalizer output stage (20 kΩ on the single-channel board), so its gains are different.

The Monte Carlo analyses are part of the main schematics. Set `tolR` (and `tolC` for the equalizer) to the component tolerance and enable the `.step param run 1 300 1` line. With the default value 0, the nominal circuit is simulated.

### 1. Three-Band Equalizer

**Frequency Response Analysis**

Each band potentiometer is swept from 1 kΩ to 10 kΩ while the other two stay at 10 kΩ.

| Low band | Mid band | High band |
|:---:|:---:|:---:|
| <img src="AudioMixer%20-%20LTSpice/3bEq/results/img/3%20Band%20EQ%20low%20band%20control%20%28Rl%201k-10k%29.png" alt="3 Band EQ low band control (Rl 1k-10k)"/> | <img src="AudioMixer%20-%20LTSpice/3bEq/results/img/3%20Band%20EQ%20mid%20band%20control%20%28Rm%201k-10k%29.png" alt="3 Band EQ mid band control (Rm 1k-10k)"/> | <img src="AudioMixer%20-%20LTSpice/3bEq/results/img/3%20Band%20EQ%20high%20band%20control%20%28Rh%201k-10k%29.png" alt="3 Band EQ high band control (Rh 1k-10k)"/> |

**Flat Frequency Response Analysis**

The overall frequency response is evaluated with all equalizer controls in their neutral positions.

![3 Band EQ flat response](AudioMixer%20-%20LTSpice/3bEq/results/img/3%20Band%20EQ%20flat%20response.png)

**Monte Carlo Frequency Response Analysis**

A 300-run Monte Carlo analysis evaluates the effect of component tolerances on the equalizer response. It uses 1% resistor tolerances (0603 package) and 10% ceramic X7R capacitor tolerances. At 1 kHz the gain is 6.5 dB ± 0.4 dB (σ = 0.16 dB). The largest spread is around the low/mid crossover (200–500 Hz).

![3 Band EQ Monte Carlo (300 runs)](AudioMixer%20-%20LTSpice/3bEq/results/img/3%20Band%20EQ%20Monte%20Carlo%20%28300%20runs%29.png)

### 2. Microphone/Line Preamplifier

**AC Frequency Response Analysis**

The frequency response of the XLR and line inputs is evaluated at maximum gain (gain potentiometer at 0 Ω) and at minimum gain (10 kΩ). The line input source includes a ×10 factor that represents the higher line level, so its curve sits 20 dB above the real preamplifier gain.

**XLR Preamplifier:**

![XLR preamplifier frequency response (Gmax, Gmin)](AudioMixer%20-%20LTSpice/Mic-Line%20amplifier/results/img/XLR%20preamplifier%20frequency%20response%20%28Gmax,%20Gmin%29.png)

**Line Preamplifier:**

![Line preamplifier frequency response (Gmax, Gmin)](AudioMixer%20-%20LTSpice/Mic-Line%20amplifier/results/img/Line%20preamplifier%20frequency%20response%20%28Gmax,%20Gmin%29.png)

**Monte Carlo AC Analysis**

A 300-run Monte Carlo analysis with 1% resistors evaluates the spread of the XLR preamplifier gain at maximum and minimum gain. At 1 kHz the gain is 45.6 dB ± 0.25 dB at maximum and 9.1 dB ± 0.2 dB at minimum (σ ≈ 0.07 dB).

| Maximum gain | Minimum gain |
|:---:|:---:|
| <img src="AudioMixer%20-%20LTSpice/Mic-Line%20amplifier/results/img/XLR%20preamplifier%20Monte%20Carlo%20Gmax%20%28300%20runs%29.png" alt="XLR preamplifier Monte Carlo Gmax (300 runs)"/> | <img src="AudioMixer%20-%20LTSpice/Mic-Line%20amplifier/results/img/XLR%20preamplifier%20Monte%20Carlo%20Gmin%20%28300%20runs%29.png" alt="XLR preamplifier Monte Carlo Gmin (300 runs)"/> |

**Transient Response Analysis – 5 kHz Differential Input**

A 5 kHz, 30 mV differential sinusoidal signal is applied to the XLR preamplifier, with the gain at maximum and at minimum.

**Input Signal:**

![XLR 5kHz differential input](AudioMixer%20-%20LTSpice/Mic-Line%20amplifier/results/img/XLR%205kHz%20differential%20input.png)

**Maximum Gain Configuration:**

![XLR preamplifier 5kHz response Gmax](AudioMixer%20-%20LTSpice/Mic-Line%20amplifier/results/img/XLR%20preamplifier%205kHz%20response%20Gmax.png)

**Minimum Gain Configuration:**

![XLR preamplifier 5kHz response Gmin](AudioMixer%20-%20LTSpice/Mic-Line%20amplifier/results/img/XLR%20preamplifier%205kHz%20response%20Gmin.png)

**Noise Analysis**

The XLR and line preamplifiers are always summed at the output (R34/R35 on the board), so the output noise is the same whichever input is in use. The simulated output noise density at maximum gain gives 130 µVrms in the 20 Hz – 20 kHz band. Referred to the input, this is about 0.7 µVrms for the XLR input (45.6 dB gain). For the line input it is about 7 µVrms (25.4 dB gain).

![Preamplifier output noise density (Gmax)](AudioMixer%20-%20LTSpice/Mic-Line%20amplifier/results/img/Preamplifier%20output%20noise%20density%20%28Gmax%29.png)

### 3. Mixer

The simulation matches the mixer board. Four input buffers drive the inverting summing amplifier, followed by the volume potentiometer and two complementary push-pull output stages, one in phase and one inverted. Each output stage has 1N914 bias diodes with 4.7 kΩ bias resistors, BCX56/BCX53 transistors with 10 Ω emitter resistors, and a 22 Ω series resistor before the 10 µF output capacitor.

**Transient Response Analysis**

All four inputs are driven with a 1 Vpk, 5 kHz sine. The two outputs are 4 Vpk and in antiphase.

![Mixer 5kHz transient response (4 inputs, 1 Vpk)](AudioMixer%20-%20LTSpice/4ChannelMixer/results/img/Mixer%205kHz%20transient%20response%20%284%20inputs,%201%20Vpk%29.png)

**AC Frequency Response Analysis**

![Mixer frequency response](AudioMixer%20-%20LTSpice/4ChannelMixer/results/img/Mixer%20frequency%20response.png)

**Monte Carlo AC Analysis**

A 300-run Monte Carlo analysis with 1% resistors evaluates the gain spread of both outputs. With all four inputs driven, the gain is 12.0 dB ± 0.25 dB (σ = 0.09 dB) and the −3 dB bandwidth is about 580 kHz.

![Mixer Monte Carlo (300 runs)](AudioMixer%20-%20LTSpice/4ChannelMixer/results/img/Mixer%20Monte%20Carlo%20%28300%20runs%29.png)

**Output Short-Circuit Test**

With a 1 Ω load and the outputs driven into saturation, the output current is limited to about 220 mA peak. The base current that the 4.7 kΩ bias resistors can supply (about 3 mA) limits the drive. The current does not rise in proportion because the transistor gain drops at high collector current. The current flows through the BCX56 on the positive half-wave and the BCX53 on the negative one. At rest, each bias resistor dissipates about 45 mW, within the 100 mW rating of the 0603 package. A peak output current of about 220 mA is the design limit, and it is enough for line-level loads and headphones.

![Mixer output short circuit (Rload 1 ohm)](AudioMixer%20-%20LTSpice/4ChannelMixer/results/img/Mixer%20output%20short%20circuit%20%28Rload%201%20ohm%29.png)

### 4. Clipping Indicator

A single 1 ms pulse of +12 V, 0 V and −12 V is applied to the detector input. Both polarities trip the window comparator. The LED current (about 8 mA) is held for roughly 65 ms after the pulse, while the Darlington base node recovers through the 3.3 MΩ pull-up resistor.

![Clip LED - 1 ms pulse response](AudioMixer%20-%20LTSpice/ClippingLed/results/img/Clip%20LED%20-%201%20ms%20pulse%20response.png)

### 5. Power Supply Rail Splitter

The board is supplied with a single 30 V supply, and the load on the virtual ground is swept by DC analysis from −500 mA to +500 mA. The op-amp loop holds the virtual ground at 15.000 V across the whole range. The BCX56 supplies the positive load current and the BCX53 sinks the negative one. At 500 mA they need about 5 mA and 2 mA of base current from the op-amp. The simulation uses the ADTL082 model from the LTspice library in place of the LM321 fitted on the board.

![Rail splitter - DC load regulation](AudioMixer%20-%20LTSpice/PowerSupplySplitter/results/img/Rail%20splitter%20-%20DC%20load%20regulation.png)

## PCB Design

The PCB development is carried out in KiCad. The modular approach separates the main mixer board from the input signal-conditioning circuitry.

### 1. Four-Channel Mixer Board

The `4ChannelMixerBoard` project contains the PCB design and schematic for the four-channel mixer board.

The board is intended to provide the central platform for combining the individual audio channels.

![4 Channel Mixer PCB](img/4ChannelMixer%20PCB.png)

### 2. Single-Channel Microphone/Line Board

The `SignalConditioning - OneChannel - Mic-Line` project contains the signal-conditioning design for a single microphone/line input channel.
The PCB layout brings the microphone/line preamplifier, three-band equalizer, level and FX-send circuitry, and power supply together on a single board.

![Single-channel microphone/line signal-conditioning PCB](img/SignalConditioning%20-%20OneChannel%20-%20Mic-Line%20PCB.png)

The project includes the following schematic sections:

- Microphone/line preamplifier.
- Three-band equalizer.
- Level control and FX-send circuitry.
- Power supply.

### 3. Two-Channel Line Board

The `SignalConditioning - TwoChannels - R-L-Line` project contains a two-channel signal-conditioning configuration intended for right and left line-level signals.

Its schematic is organized around the same functional blocks as the single-channel version, adapted for a stereo input configuration.

Each 3.5 mm input is a balanced mono input (tip = hot, ring = cold), one for the right channel and one for the left channel. To connect a stereo source such as a phone, use a splitter cable from one stereo jack (TRS, L/R) to two mono jacks (TS): the L plug goes to the left input and the R plug to the right input. Plugging a stereo cable directly into one input would give the difference L − R.

![Dual-channel Left-Right channel signal-conditioning PCB](img/SignalConditioning%20-%20TwoChannels%20-%20LeftRight%20PCB.png)

## Production

Each board folder contains a `production/` folder with the files for PCB manufacturing and SMT assembly (JLCPCB format):

| File | Content |
|---|---|
| `<board>.zip` | Gerber files (copper, solder mask, paste, silkscreen, board outline) and Excellon drill files (PTH and NPTH separate) |
| `bom.csv` | Bill of materials grouped by value and footprint, with the LCSC part number |
| `positions.csv` | Component placement (centre X/Y, rotation, top/bottom layer) |
| `designators.csv` | Designator list |
| `netlist.ipc` | IPC-D-356 netlist for the electrical test |

| Board | Size | Layers | Thickness |
|---|:---:|:---:|:---:|
| Four-channel mixer | 100 × 100 mm | 2 | 1.6 mm |
| Single-channel mic/line | 100 × 41 mm | 2 | 1.6 mm |
| Two-channel line | 100 × 41 mm | 2 | 1.6 mm |

Design rules: tracks 0.5 mm (signal) and 1 mm (power), vias 0.7/0.3 mm and 1.2/0.6 mm, minimum clearance 0.2 mm. All boards pass ERC and DRC with no errors, and the PCBs match the schematics.

Every component in the BOM has an LCSC part number except the pin headers and the test points, which are generic parts and are fitted by hand.

### Assembly Notes

The jumpers are left open on the boards and are closed by hand after assembly:

| Board | Jumper | Function |
|---|---|---|
| Four-channel mixer | `JP1` (SingleSupply) | Enables the rail splitter. Close it only with a single supply, and on one board only (see [Power Supply Rail Splitter](#5-power-supply-rail-splitter)) |
| Four-channel mixer | `J1`, `J2`, `J15` | Output mode of each jack: `DiffOut` (pins 1–2) for a balanced output, `RingToGND` (pins 2–3) for an unbalanced output |
| Single-channel mic/line | `JP9` (SingleSupply) | Rail splitter, as above (normally open) |
| Single-channel mic/line | `J5` (PH switch) | Enables the +48 V phantom supply on the XLR input |
| Single- and two-channel | `JP1`–`JP8` (Phase) | Input polarity. Bridge `JP1`+`JP4` and `JP5`+`JP8` for normal polarity (Phase_0), or `JP2`+`JP3` and `JP6`+`JP7` to invert it. Without one pair bridged per input there is no signal |
| Two-channel line | `JP9` (SingleSupply) | Rail splitter, as above (normally open) |

### First Power-Up

1. Before fitting any jumper, check that there is no short circuit between VCC, VSS and GND.
2. Power the boards one at a time with a current-limited supply and check the current draw.
3. With a single supply, close only the `SingleSupply` jumper of the mixer and check that the virtual ground sits at half the supply voltage. Check it with an oscilloscope for oscillation.
4. Check that the DC level at the op-amp outputs is close to 0 V.
5. Connect the +48 V phantom supply only after the audio path has been checked, and keep it at 48 V.

## Repository Structure

```text
.
├── README.md
│
├── AudioMixer - LTSpice/
│   ├── 3bEq/                    # three-band equalizer (NE5532)
│   │   ├── AudioMixer - 3bEq.asc
│   │   ├── NE5532.sub
│   │   └── results/             # .txt exports, img/ (PNG), pdf/
│   ├── 4ChannelMixer/           # summing amp + push-pull output stages
│   │   ├── 4ChannelMixer.asc
│   │   ├── BCX56.spice, BCX5316Q.spice, NE5532.sub
│   │   └── results/
│   ├── ClippingLed/             # window comparator + Darlington hold
│   │   ├── ClippingLed.asc
│   │   ├── lm393.lib, MMBTA14.sub
│   │   └── results/
│   ├── Mic-Line amplifier/      # XLR + line preamplifiers
│   │   ├── AudioMixer - Mic-Line-amp.asc
│   │   ├── NE5532.sub
│   │   └── results/
│   └── PowerSupplySplitter/     # virtual-ground rail splitter
│       ├── PowerSupplySplitter.asc
│       ├── BCX56.spice, BCX5316Q.spice
│       └── results/
│
├── AudioMixer - ModularBoards/
│   ├── spec.txt
│   ├── 4ChannelMixerBoard/
│   │   ├── Mixer_circuit.kicad_pro / .kicad_sch / .kicad_pcb
│   │   └── production/          # Gerber/drill zip, BOM, positions, IPC netlist
│   ├── SignalConditioning - OneChannel - Mic-Line/
│   │   ├── AudioMixer.kicad_pro / .kicad_sch / .kicad_pcb
│   │   ├── Mic-Line_preamp, 3_band_equalizer, Level_and_FXSend, Power_supply (.kicad_sch)
│   │   └── production/
│   └── SignalConditioning - TwoChannels - R-L-Line/
│       ├── AudioMixer.kicad_pro / .kicad_sch / .kicad_pcb
│       ├── Mic-Line_preamp, 3_band_equalizer, Level_and_FXSend, Power_supply (.kicad_sch)
│       └── production/
│
└── img/                         # circuit diagrams and PCB renders
```
