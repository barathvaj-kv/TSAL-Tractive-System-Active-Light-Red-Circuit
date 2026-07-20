# TSAL-Tractive-System-Active-Light-Red-Circuit
Designed and simulated a TSAL (Tractive System Active Light) Red Circuit in Proteus for a Formula Student electric vehicle. The circuit controls the red TSAL indicator based on the tractive system status, demonstrating automotive safety circuit design, digital logic implementation, and simulation-based verification.

# TSAL (Tractive System Active Light) Red Circuit

## Overview

This project presents the design and simulation of a **Tractive System Active Light (TSAL) Red Circuit** using **Proteus Design Suite**. The circuit is intended for Formula Student Electric Vehicle applications, where the TSAL provides a visual indication that the vehicle's high-voltage tractive system is active.

The design combines voltage sensing, electrical isolation, signal conditioning, and timing circuitry to control the TSAL LED while ensuring safe isolation between the high-voltage sensing stage and the low-voltage control electronics.

---

## Objectives

- Design a TSAL Red Circuit for an electric vehicle.
- Detect the tractive system voltage.
- Provide electrical isolation between the high-voltage and low-voltage sections.
- Generate the required TSAL output using a 555 timer circuit.
- Validate the circuit through Proteus simulation.

---

## Features

- High-voltage detection using an LM393 comparator
- Electrical isolation using a PC817 optocoupler
- LED control using a 555 timer
- PNP transistor driver stage
- Simulated completely in Proteus Design Suite
- Modular and easy to understand

---

## Components Used

| Component | Purpose |
|-----------|---------|
| LM393 Comparator | High-voltage detection |
| PC817 Optocoupler | Galvanic isolation |
| NE555 Timer | Output signal generation |
| BC557 PNP Transistor | LED driving stage |
| LED | TSAL Red Indicator |
| Resistors | Voltage divider and biasing |
| Capacitor | Timer configuration |
| DC Voltage Sources | Simulation power supplies |

---

## Circuit Description

The circuit is divided into four functional blocks:

### 1. Voltage Detection

The LM393 comparator continuously monitors the input voltage using a resistor divider. When the sensed voltage exceeds the reference voltage, the comparator output changes state.

### 2. Isolation Stage

The comparator output drives a PC817 optocoupler, providing galvanic isolation between the high-voltage sensing circuit and the low-voltage control circuit. This improves electrical safety and protects sensitive electronics.

### 3. Timer Circuit

The isolated signal triggers a 555 timer configured to generate the required output for the TSAL indicator. The timing components determine the LED activation characteristics.

### 4. LED Driver

A BC557 PNP transistor is used to drive the TSAL red LED. The transistor ensures reliable switching and provides sufficient current for the indicator.

---

## Working Principle

1. The input voltage is monitored by the LM393 comparator.
2. When the voltage exceeds the preset threshold, the comparator output activates the PC817 optocoupler.
3. The optocoupler transfers the signal while maintaining electrical isolation.
4. The isolated signal enables the 555 timer circuit.
5. The timer drives the BC557 transistor.
6. The transistor switches the TSAL Red LED ON, indicating that the tractive system is active.

---

## Software Used

- Proteus Design Suite
- Git
- GitHub

---

## Repository Structure

```
TSAL-Red-Circuit/
│
├── README.md
├── TSAL_Red_Circuit.pdsprj
├── Images/
│   ├── Circuit.png


```

---

## Simulation

The circuit was verified in Proteus by applying different input voltages and observing the operation of the TSAL LED.

### Normal Condition

- Input voltage below threshold
- Comparator output LOW
- Optocoupler OFF
- 555 Timer disabled
- TSAL LED OFF

### Active Condition

- Input voltage above threshold
- Comparator output HIGH
- Optocoupler activated
- 555 Timer enabled
- BC557 switches ON
- TSAL LED ON

---

## Future Improvements

- PCB implementation
- Hardware testing
- Adjustable threshold voltage
- Fault detection and diagnostics
- Integration with complete Formula Student shutdown circuitry

---

## Learning Outcomes

This project provided practical experience in:

- Analog comparator circuits
- Optocoupler-based isolation
- 555 timer applications
- Transistor switching circuits
- Automotive safety electronics
- Circuit simulation using Proteus

---


## Author

**Barathvaj**


