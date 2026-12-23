# Bluetooth Controlled Fan

CS/EE 120B Introduction to Embedded Systems, University of California, Riverside (Fall 2022)

This project is a Bluetooth controlled fan, where the speed of the fan is controlled by my phone, which sends a signal to the Bluetooth module. There are three speeds: LOW, MEDIUM, and HIGH. The current speed is displayed on a Nokia 5110 LCD screen.

<p align="center">
  <img height="320" alt="Wiring diagram" src="https://github.com/user-attachments/assets/63d3f8a4-868c-4ec7-97ac-7b1524799b11" />
  <img height="320" alt="Working build" src="https://github.com/user-attachments/assets/969c4544-5452-47dc-bdbe-62873661d533" />
</p>

## Demo videos

- Part 1: https://www.youtube.com/watch?v=JhG9Bn_G15k
- Part 2: https://www.youtube.com/watch?v=HCMBpplHjoU

## How to use it

Download the DSDTECH Bluetooth app on iPhone, connect to the Bluetooth module, and send a number from 0 to 3:

| Phone sends | Fan speed | Duty cycle |
|---|---|---|
| `0` | Off | 0% |
| `1` | LOW | about 20% |
| `2` | MEDIUM | about 60% |
| `3` | HIGH | about 90% |

## How it works

The Arduino runs three concurrent tasks with a simple task scheduler, each written as a state machine:

1. **Bluetooth input (every 1 ms):** reads the command sent from the phone over the Bluetooth module
2. **Motor control (every 1 ms):** turns the motor driver input on and off in a repeating cycle to set the fan speed (software PWM)
3. **LCD display (every 100 ms):** draws LOW, MEDIUM or HIGH on the Nokia 5110 LCD by sending custom character bitmaps over SPI

## Hardware

- Arduino Uno
- Bluetooth module (SoftwareSerial on pins 2 and 3)
- L293 H-bridge motor driver
- DC motor with fan blade
- Nokia 5110 LCD (SPI)
- Breadboard, jumper wires and resistors

## Files

| File | What it is |
|---|---|
| `main.cpp` | Arduino code for the task scheduler, Bluetooth input, motor control and LCD display |
| `sguna009_custom_lab_report.pdf` | Lab report with the wiring diagram, task diagram and state machine diagrams |
