# 3-Channel EEG Signal Acquisition Front End

A multi-stage EEG signal acquisition front end designed to capture, amplify, filter, and observe low-amplitude EEG signals. The system combines an instrumentation amplifier, Sallen-Key filters, a 50 Hz notch filter, and a final gain stage to achieve an overall voltage gain of approximately **50,000**.

---

## Overview

EEG signals typically have amplitudes in the range of **10–100 µV** and are highly susceptible to noise, electrode offsets, and power-line interference.

This project implements a multi-stage analog front end to progressively amplify and condition these weak signals before observation on a DSO.

The overall signal path is:

    Scalp Electrodes
            ↓
    Instrumentation Amplifier
            ↓
    High-Pass Filter
            ↓
    50 Hz Notch Filter
            ↓
    Cascaded Low-Pass Filter
            ↓
    Final Gain Stage
            ↓
    DSO / EEG Observation

---

## System Design

The circuit is divided into five main stages:

1. **Instrumentation Amplifier** — Provides high input impedance, initial amplification, and common-mode noise rejection.
2. **High-Pass Filter** — Removes DC offsets and low-frequency drift.
3. **50 Hz Notch Filter** — Suppresses power-line interference.
4. **Low-Pass Filter** — Attenuates high-frequency noise.
5. **Final Gain Stage** — Amplifies the filtered signal for observation.

Each stage was individually tested before integrating the complete system.

## Testing and Verification

The system was verified through:

- Individual testing of each amplification and filtering stage
- Bode plot analysis for the filters
- Gain and CMRR measurements
- Testing with millivolt and microvolt-level signals
- Hardware implementation and measurement
- EEG signal acquisition using scalp electrodes

An eye-blink test was performed to verify the acquisition of biological signals. Observable voltage variations were successfully detected, and the captured signal showed frequency components within the expected EEG range.

---

## Overall Results

| Parameter | Theoretical | Simulation | Hardware |
|---|---:|---:|---:|
| Final Gain | 51,510 | 50,147 | 50,350 |
| LPF Cutoff | 200 Hz | 115.9 Hz | 500 Hz |
| HPF Cutoff | 0.5 Hz | 629.9 mHz | — |
| Notch Frequency | 48.2 Hz | 52.9 Hz | 50.3 Hz |

The differences between theoretical, simulated, and hardware results were mainly caused by component tolerances, breadboard parasitics, wiring effects, and external noise.

---

## Challenges Faced

Some of the main challenges encountered were:

- Noise during microvolt-level signal acquisition
- Limited performance of the initial discrete instrumentation amplifier
- Changes in filter response after circuit integration
- Difficulty in observing very small signals using the available DSO

The discrete instrumentation amplifier was eventually replaced with the **INA128 IC**, which provided better common-mode noise rejection and improved stability.

---

## Future Improvements

Possible future improvements include:

- Designing the circuit on a PCB to reduce parasitic noise
- Adding a microcontroller for signal storage and processing
- Implementing wireless data transmission
- Expanding the system to support additional EEG channels

---

## Conclusion

This project demonstrates the design, simulation, and hardware implementation of a multi-stage EEG signal acquisition front end.

The system successfully amplifies and filters low-amplitude EEG signals, suppresses 50 Hz power-line interference, and achieves an overall voltage gain of approximately **50,000**.

The final system was successfully tested using an eye-blink experiment, demonstrating its ability to acquire observable biological signals and providing a foundation for future multi-channel and portable EEG systems.
