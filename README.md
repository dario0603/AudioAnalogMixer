# Analog Audio Mixer

<p align="left">
  <img src="https://img.shields.io/badge/KiCad-PCB%20Design-314CB0?style=flat&logo=kicad&logoColor=white" alt="KiCad"/>
  <img src="https://img.shields.io/badge/LTspice-Simulation-blue?style=flat" alt="LTspice"/>
  <img src="https://img.shields.io/badge/Status-Done-success?style=flat" alt="Status: Done"/>
  <img src="https://img.shields.io/badge/Testing-Not%20Tested-lightgrey?style=flat" alt="Not Tested"/>
</p>

## Overview

Design and development of a **modular analog audio mixer**, combining circuit simulation and PCB design. The project focuses on audio signal conditioning, equalization, level control, and the integration of multiple input channels into a modular mixer architecture.

The design is divided into two main development areas:

- **LTspice simulations:** individual analog circuit blocks are simulated and evaluated before hardware implementation.
- **KiCad designs:** modular PCB boards are developed to organize the mixer circuitry into functional sections.

The current design includes microphone/line signal conditioning, a three-band equalizer, level and FX-send circuitry, a clipping indicator, and a four-channel mixer board.

The project is still under development. Circuit design, simulation, and PCB integration are ongoing, and the current files should be considered work in progress rather than a finalized hardware design.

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

![Microphone and line amplifier](img/mic-line-amplifier.png)

### 2. Three-Band Equalizer

The three-band equalizer provides independent control over the low-, mid-, and high-frequency portions of the audio spectrum.

The frequency response is evaluated through LTspice AC analysis. Different equalizer settings are compared to investigate how the circuit affects the audio signal across the frequency range.

![Three-band audio equalizer](img/3-band-equalizer.png)

### 3. Mixer Unit

This stage combines the signals processed by the input stages (microphone/line preamplifier and three-band equalizer), summing the individual channels to generate the final audio output. The output is provided in differential mode through two dedicated buffer amplifiers, ensuring proper signal driving capability and output impedance.

![Mixer unit](img/4channmixer.png)

### 4. Clipping Indicator

A dedicated clipping-indicator circuit is included in the LTspice project.

The circuit uses an LM393 comparator model to detect signal levels approaching the selected clipping threshold. The output can be used to drive an LED, providing a visual indication of excessive signal amplitude.

![Microphone clipping LED circuit](img/clippingledcircuit.png)

The comparator circuit is simulated separately to allow its operation and threshold behavior to be evaluated independently of the complete mixer.

## Simulations

### 1. Three-Band Equalizer

**Frequency Response Analysis**

The frequency response of the three-band equalizer is analyzed for different control settings, including low-frequency, mid-frequency, and high-frequency attenuation.

| Low-frequency cut | Mid-frequency cut | High-frequency cut |
|:---:|:---:|:---:|
| ![Low-frequency cut](img/bode_diagram_low_cut.png) | ![Mid-frequency cut](img/bode_diagram_medium_cut.png) | ![High-frequency cut](img/bode_diagram_high_cut.png) |

**Flat Frequency Response Analysis**

The overall frequency response is evaluated with all equalizer controls set to their neutral positions.

![Frequency response without any cut frequency](img/bode_diagram.png)

**Monte Carlo Frequency Response Analysis**

A Monte Carlo analysis is performed to evaluate the effect of component tolerances on the equalizer response, considering 1% resistor tolerances (0603 package) and 10% ceramic X7R capacitor tolerances.

![Monte Carlo frequency response without any cutoff frequency](img/AudioMixer%20-%203bEq_bode_montecarlo.png)

### 2. Microphone/Line Preamplifier

**AC Frequency Response Analysis**

The frequency response of the line and XLR preamplifier configurations is evaluated through LTspice AC analysis to characterize their behavior across the audio frequency range.

**Line Preamplifier:**

![Line preamplifier frequency response](img/Line%20preamplifier%20frequency%20response.png)

**XLR Preamplifier:**

![XLR preamplifier frequency response](img/XLR%20preamplifier%20frequency%20response.png)

**Transient Response Analysis – 5 kHz Differential Input**

A 5 kHz differential sinusoidal signal is applied to the XLR preamplifier to evaluate its transient response under maximum and minimum gain configurations.

**Input Signal:**

![XLR 5 kHz differential sinusoidal input](img/XLR%205kHz%20Differential%20Sinusoidal%20input.png)

**Maximum Gain Configuration:**

![XLR preamplifier 5 kHz sinusoidal input response maximum gain](img/XLR%20Preamplifier%205kHz%20Sinusoidal%20input%20response%20Gmax.png)

**Minimum Gain Configuration:**

![XLR preamplifier 5 kHz sinusoidal input response minimum gain](img/XLR%20Preamplifier%205kHz%20Sinusoidal%20input%20response%20Gmin.png)

**Monte Carlo Transient Analysis**

A Monte Carlo simulation consisting of 300 runs is performed to evaluate the variability of the XLR preamplifier transient response due to component tolerances, considering both maximum and minimum gain configurations.

**Maximum Gain Configuration:**

![Microphone line amplifier transient Monte Carlo maximum gain](img/Mic-Line-Amp_transientMontecarlo%20Gmax.png)

**Minimum Gain Configuration:**

![Microphone line amplifier transient Monte Carlo minimum gain](img/Mic-Line-Amp_transientMontecarlo%20Gmin.png)

**Noise Analysis**

LTspice noise analysis is performed to evaluate the output noise spectral density of the preamplifier stages. Different operational-amplifier configurations are compared to investigate their noise contributions.

![Noise spectral density comparison](img/noise_comparison.png)

The noise simulations are still being refined, particularly regarding the accuracy of the operational-amplifier noise models and their consistency with datasheet specifications.

### 3. Mixer

**Transient Response Analysis**

Transient simulations are performed to evaluate the time-domain behavior of the mixer circuit.

![Mixer Transient Analysis](img/Mixer%20Transient%20Analysis.png)

**Monte Carlo Transient Analysis**

A Monte Carlo simulation consisting of 300 runs is performed to investigate output voltage variations caused by component tolerances.

![Mixer Output Voltage Monte Carlo Simulation (300 runs)](img/Mixer%20Output%20Voltage%20Monte%20Carlo%20Simulation%20(300%20runs).png)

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

![Dual-channel Left-Right channel signal-conditioning PCB](img/SignalConditioning%20-%20TwoChannels%20-%20LeftRight%20PCB.png)

## Repository Structure

```text
.
├── README.md
│
├── AudioMixer - LTSpice/
│   ├── 3bEq/
│   │   ├── AudioMixer - 3bEq.asc
│   │   ├── NE5532.sub
│   │   └── Montecarlo/
│   │
│   ├── ClippingLed/
│   │   ├── ClippingLed.asc
│   │   └── lm393.lib
│   │
│   └── Mic-Line amplifier/
│       ├── AudioMixer - Mic-Line-amp.asc
│       └── NE5532.sub
│
├── AudioMixer - ModularBoards/
│   ├── spec.txt
│   │
│   ├── 4ChannelMixerBoard/
│   │   ├── Mixer_circuit.kicad_pro
│   │   ├── Mixer_circuit.kicad_sch
│   │   └── Mixer_circuit.kicad_pcb
│   │
│   ├── SignalConditioning - OneChannel - Mic-Line/
│   │   ├── AudioMixer.kicad_pro
│   │   ├── AudioMixer.kicad_sch
│   │   ├── AudioMixer.kicad_pcb
│   │   ├── Mic-Line_preamp.kicad_sch
│   │   ├── 3_band_equalizer.kicad_sch
│   │   ├── Level_and_FXSend.kicad_sch
│   │   └── Power_supply.kicad_sch
│   │
│   └── SignalConditioning - TwoChannels - R-L-Line/
│       ├── AudioMixer.kicad_pro
│       ├── AudioMixer.kicad_sch
│       ├── AudioMixer.kicad_pcb
│       ├── Mic-Line_preamp.kicad_sch
│       ├── 3_band_equalizer.kicad_sch
│       ├── Level_and_FXSend.kicad_sch
│       └── Power_supply.kicad_sch
│
└── img/
```
