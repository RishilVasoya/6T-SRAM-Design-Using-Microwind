# 6T SRAM Design and Physical Layout Using CMOS Technology

## Project Overview

This project focuses on the design and physical layout implementation of a 6-Transistor (6T) Static Random Access Memory (SRAM) cell using Microwind 3.0.

The 6T SRAM cell stores one bit of information using two cross-coupled CMOS inverters and two access transistors.

## Design Specifications

- Design: 6T SRAM Cell
- Technology: CMOS 0.12 µm
- Software: Microwind 3.0
- Total Transistors: 6
- PMOS: 2
- NMOS: 4

## Circuit Architecture

The SRAM cell consists of:
- Two cross-coupled CMOS inverters.
- Two access NMOS transistors.
- Word Line (WL).
- Bit Line (BL).
- Complementary Bit Line (BLB).
- Storage nodes Q and QB.

## Working Operations

1. Hold Operation – Maintains stored data when WL is LOW.
2. Read Operation – Reads stored data through BL and BLB.
3. Write Operation – Stores new data through the bit lines.

## Tools Used

- Microwind 3.0
- CMOS Transistor-Level Design
- Physical Layout Design
- Analog Simulation

## Implementation Results

- Developed the six-transistor SRAM physical layout.
- Simulated BL, BLB, WL, Q and QB signals.
- Observed complementary storage-node behaviour.
- Microwind displayed no design-rule errors for the implemented layout.

## Verification Status

- Physical layout: Implemented
- Analog simulation: Performed
- DRC: No design-rule errors reported
- LVS: Pending independent verification

## Future Improvements

- Separate hold, read and write verification.
- Complete LVS verification.
- Analyze read and write delay.
- Study Static Noise Margin (SNM).
- Extend the design into a 4×4 SRAM memory array.

## Author

Rishil Vasoya

B.Tech – Electronics and Communication Engineering

Areas of Interest: VLSI Design, CMOS Circuit Design and Physical Design.

