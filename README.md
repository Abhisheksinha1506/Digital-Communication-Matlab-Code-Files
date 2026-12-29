# Digital Communication Simulations - MATLAB Code Library

![Digital-Communication-Matlab-Code-Files Architecture](docs/architecture.svg)

<details>
<summary>Technical Architecture &amp; Audit Flowchart (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph Entry["1. Entry & Interface (MATLAB)"]
        UI["Root Entry"]
    end
    subgraph Core["2. Audited Code Modules"]
        Logic["docs"]
    end
    subgraph Data["3. State, Assets & Integrations"]
        Store["Local Runtime"]
        Audit["[AUDIT] No automated test suite detected"]
    end
    UI -->|"Invokes / Events"| Logic
    Logic -->|"Reads / Writes"| Store
    Logic -.->|"Audit Finding"| Audit
```

</details>

## Overview
This repository contains a collection of MATLAB scripts designed for the simulation and visualization of various analog and digital modulation techniques used in telecommunications. These scripts serve as educational tools for understanding signal processing, waveform generation, and the fundamental principles of digital communication.

## Project Details
- **Language**: MATLAB (`.m`)
- **Primary Use Case**: Education / Signal Theory
- **Techniques Covered**: Analog, Digital, and Pulse-based modulation.

## Simulation Modules

### 1. Analog Modulation
- **AM.m**: Amplitude Modulation simulation, showing the time-domain waveform of a carrier modulated by a message signal.
- **FM.m**: Frequency Modulation, demonstrating the variation of carrier frequency in proportion to the message signal.

### 2. Digital Modulation (Shift-Keying)
- **ASK.m**: Amplitude Shift Keying, where the digital signal controls the amplitude of the carrier.
- **FSK.m**: Frequency Shift Keying, illustrating the switch between two frequencies to represent binary '0' and '1'.
- **PSK.m**: Phase Shift Keying, showing the phase changes in the carrier wave used to encode binary data.

### 3. Pulse Modulation
- **PAM.m**: Pulse Amplitude Modulation, where the message is sampled and converted into pulses of varying amplitudes.
- **PWM.m**: Pulse Width Modulation, demonstrating signal encoding via pulse duration variation.
- **PPM.m**: Pulse Position Modulation, where the message is encoded in the relative position of the pulses.

### 4. Advanced Digital Conversion
- **PCM.m**: Pulse Code Modulation, the baseline for digital telephony, showing sampling, quantization, and binary encoding.
- **DM.m**: Delta Modulation, a simpler form of PCM focus on the 'delta' or difference between samples.
- **ADM.m**: Adaptive Delta Modulation, an improvement over DM that adjusts its step-size to reduce slope overload and granular noise.

## Technical Implementation
Each script follows a standard simulation flow:
1. **Signal Generation**: Creating a modulating (message) signal and a carrier wave.
2. **Modulation Process**: Applying the specific mathematical transform (e.g., Fourier series, sampling) to create the modulated wave.
3. **Visualization**: Generating multiple plots (e.g., Message Signal, Carrier, and Modulated Signal) to compare the signals in the time domain.

## Educational Significance
This library provides a practical companion for students of Electrical Engineering and Information Theory. It allows for the experimentation with parameters like frequency, amplitude, and sampling rates to see their direct effect on signal integrity.

## How to use
- Open any `.m` file in MATLAB and run the script to see the generated signal plots.
- Modify the `f` (frequency) and `a` (amplitude) variables to observe how they impact the modulated waveform.
