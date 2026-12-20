# Electronic Digital Dice Using NE555 and CD4017

## Project Overview

This project is an Electronic Digital Dice built using the NE555 timer IC and CD4017 decade counter. It generates dice-like LED patterns to simulate the rolling of a traditional six-sided dice.

The circuit was originally built and tested on a breadboard as part of Digital Logic Design coursework. Later, the circuit was recreated in KiCad, and a two-layer PCB was designed.

## Components Used

- NE555 Timer IC – 1
- CD4017 Decade Counter IC – 1
- BC548 NPN Transistors – 4
- 10kΩ Resistors – 14
- 220Ω Resistors – 5
- 1µF Capacitor – 1
- 10nF Capacitor – 1
- LEDs – 8
- Push Button – 1

## Working Principle

The NE555 timer operates in astable mode and generates continuous clock pulses. These pulses are supplied to the CD4017 decade counter, which activates its output pins sequentially.

A transistor and resistor network controls the LED combinations to display patterns representing the numbers on a traditional six-sided dice.

The push button is used to control the dice operation.

## Hardware Implementation

The original circuit was assembled and successfully tested on a breadboard.

![Actual Hardware](Images/actual_hardware.jpg)

## Circuit Schematic

The circuit schematic was recreated using KiCad.

![Circuit Schematic](Images/circuit_schematic.png)

## PCB Design

A two-layer PCB was designed in KiCad based on the circuit schematic.

![PCB Layout](Images/pcb_layout.png)

## 3D PCB Visualization

The 3D viewer in KiCad was used to visualize the proposed PCB design.

![PCB 3D Model](Images/pcb_3d_model.png)

## Tools Used

- KiCad for schematic capture and PCB design
- NE555 timer for clock pulse generation
- CD4017 decade counter for sequential output generation
- BC548 transistors for LED control
- Digital electronics for circuit implementation

## Project Status

- Breadboard implementation: Completed
- Hardware testing: Completed
- Circuit schematic: Completed
- Two-layer PCB design: Completed
- 3D PCB visualization: Completed
- PCB manufacturing: Pending
- PCB testing: Pending

## Author

Thejus M

Electronics and Communication Engineering