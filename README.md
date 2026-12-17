# AnalogLink – Binary FSK Transceiver

## Project Overview
AnalogLink is a circuit-level design and simulation of a Binary Frequency Shift Keying (BFSK) communication system using LTspice. The project demonstrates digital data transmission through frequency modulation and subsequent signal recovery using analog signal-processing techniques.

## Key Features
- Binary FSK modulation
- Dual-frequency carrier generation
- Frequency-selective RLC filtering
- Diode-based envelope detection
- Comparator-based digital signal recovery
- Transient waveform analysis

## System Architecture
Digital Input → FSK Modulator → RLC Filter → Envelope Detector → Comparator → Recovered Digital Output

## Technical Specifications

| Parameter | Specification |
|---|---|
| Modulation | Binary FSK |
| Carrier frequencies | 1 kHz and 2 kHz |
| Digital logic levels | 0 V and 5 V |
| Simulation tool | LTspice |
| Analysis | Transient simulation |

### Circuit Schematic

![Circuit Schematic](Circuit_Schematic.png)

### Input and Recovered Output

![Simulation Waveforms](Input_vs_Recovered_Output.png)

### Complete Circuit Simulation

![Complete Simulation](Complete_Simulation.png)


## Simulation Results
The simulation demonstrates the recovery of transmitted digital information, with an observable propagation delay introduced by the receiver circuitry.

## Skills Demonstrated
- Analog circuit design
- Digital communication systems
- Signal processing
- Circuit simulation
- Frequency-selective filtering
- Waveform analysis

## Future Enhancements
- Receiver delay optimization
- Noise immunity analysis
- Bit error rate evaluation
- Hardware implementation and validation

## Author
Shahid Khan Pathan

B.Tech – Electronics and Communication Engineering

SRM University AP

## Project Status

Successfully completed the circuit design and functional simulation of the Binary FSK communication system using LTspice, demonstrating digital signal transmission and recovery.
