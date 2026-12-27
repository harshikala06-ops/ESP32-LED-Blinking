# ESP32 LED Blinking Project

## Project Overview

A beginner-level Embedded Systems project using ESP32 GPIO programming to control an LED.

## Objective

To understand GPIO configuration, digital output operations and time-delay functions using Embedded C/C++.


# ESP32 LED Blinking Project

## Project Overview
A beginner-level Embedded Systems project using ESP32 GPIO programming to control an LED.

## Objective
To understand digital output, GPIO configuration and time-delay functions using Embedded C/C++.

## Microcontroller
ESP32 DevKit

## Programming Language
Embedded C/C++ (Arduino framework)

## Components
- ESP32 development board
- LED
- 220Ω current-limiting resistor
- Connecting wires

## Circuit Connections

| Component | ESP32 connection |
|---|---|
| LED Anode (+) | GPIO 2 through 220Ω resistor |
| LED Cathode (-) | GND |

## Working Principle
1. ESP32 configures GPIO 2 as an output.
2. LED turns ON for one second.
3. LED turns OFF for one second.
4. The process repeats continuously.

## Source Code
See `sketch.ino` in this repository.

## Simulation
Developed and tested using Wokwi ESP32 Simulator.

**Wokwi Project:** https://wokwi.com/projects/484544048612518913 

## Learning Outcomes
- ESP32 GPIO configuration
- Digital input/output fundamentals
- Embedded C/C++ programming
- Circuit simulation and testing

## Future Improvements
- Add push-button control.
- Add multiple LED outputs.
- Implement LED control using Wi-Fi.

**Project Status:** Simulation completed.
