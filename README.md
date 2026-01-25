# 🚗 FPGA Based Obstacle Detection & Parking Sensor

![Platform](https://img.shields.io/badge/Platform-Basys3%20FPGA-orange)
![Language](https://img.shields.io/badge/Language-VHDL-blue)
![Sensor](https://img.shields.io/badge/Sensor-HC--SR04-green)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 📖 Project Overview
[cite_start]Reversing into narrow garages or poorly lit areas is stressful and risky due to limited visibility[cite: 20]. This project implements a **Digital Parking Sensor System** on an FPGA to solve this problem. [cite_start]It measures the distance to obstacles in real-time and provides visual (LCD & LEDs) and auditory (Buzzer) warnings to prevent collisions[cite: 23, 26].

[cite_start]**Key Goal:** Enhance driver safety with a high-precision digital assistant[cite: 25].

## ⚙️ Technical Specifications & Architecture

### 1. Distance Calculation Logic (High Precision)
The system uses the **HC-SR04** ultrasonic sensor.
* **Math Model:** Sound travels 1 cm in approx. [cite_start]**58 µs** (5800 clock cycles at 100 MHz)[cite: 40, 41].
* [cite_start]**Precision:** The VHDL counter increments every 58 cycles, achieving a measurement resolution of **0.01 cm (0.1 mm)** without using floating-point arithmetic[cite: 45, 46].

### 2. Finite State Machine (FSM) - Alert Levels
[cite_start]The system automatically switches between 3 safety states based on distance[cite: 111]:

| State | Distance Range | LED Output | Buzzer Output |
| :--- | :--- | :--- | :--- |
| **SAFE** | > 10 cm | 🟢 Green (Constant ON) | 🔇 Silent |
| **WARNING** | 5 cm - 10 cm | 🟡 Yellow (Blinks @ 1Hz) | 🔉 Low Frequency Beep |
| **DANGER** | 0 cm - 5 cm | 🔴 Red (Blinks @ 4Hz) | 🔊 High Frequency Alarm |

[cite_start]*(See Source [cite: 132] for detailed state transitions)*

### 3. Power & Control Modes (Button Controlled)
[cite_start]A single push-button cycles through 4 operational modes to manage power consumption[cite: 64]:
* [cite_start]**Mode 1 (Full Active):** LCD, 7-Segment, LEDs, and Buzzer are ALL active[cite: 66].
* [cite_start]**Mode 2 (LCD Only):** 7-Segment display is disabled to save power[cite: 67].
* [cite_start]**Mode 3 (7-Seg Only):** LCD is disabled; only 7-Segment shows distance[cite: 68].
* [cite_start]**Mode 4 (Standby):** System is completely OFF (Low power state)[cite: 65].

## 🛠️ Hardware & Pin Mapping
The project is deployed on the **Digilent Basys 3** board.

* [cite_start]**PMOD JA:** Used for Sensor (Trig/Echo), Buzzer, and RGB LEDs[cite: 74].
* [cite_start]**PMOD JB:** Used for the LCD Screen (4-bit Parallel Mode)[cite: 51, 75].
* [cite_start]**Onboard:** 4-Digit 7-Segment Display (Multiplexed)[cite: 58].

## 👥 Team Members
[cite_start]This project was developed by **Group 4** as part of the EE2003 Digital Design course[cite: 5, 7]:
* **Canberk Suner** (System Architecture & VHDL)
* **Ömer Faruk Kocaoğlu** (Simulation & Verification)
* **Resul Argın** (Hardware Integration)
* **Yusuf Polat** (Documentation & Presentation)

## 📄 Documentation
For a detailed explanation of the wiring, state diagrams, and simulation results, please refer to the full project report:
[Download Project Report PDF](docs/Group4ProjectReport.pdf)

---
*Created for Marmara University Engineering Faculty.*
