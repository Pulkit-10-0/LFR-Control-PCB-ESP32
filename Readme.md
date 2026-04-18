# Line Follower Robot (LFR) Control PCB

![EDA](https://img.shields.io/badge/EDA-KiCad-blue)
![Domain](https://img.shields.io/badge/Domain-Robotics-green)
![Type](https://img.shields.io/badge/Type-Control%20PCB-orange)
![MCU](https://img.shields.io/badge/MCU-ESP32-red)
![Sensors](https://img.shields.io/badge/Sensors-IR%20Array-purple)
![Status](https://img.shields.io/badge/Status-Completed-success)

A custom-designed PCB for a Line Follower Robot (LFR) integrating ESP32, motor driver connections(TB6612FNG), and IR sensor arrays. The board is designed to simplify wiring, improve reliability, and provide a structured layout for robotics prototyping.

---

## Preview

### PCB Layout
![PCB](Images/pcb.png)

### 3D View (front)
![3D](Images/pcb_3d.png)

### 3D View (back)
![Routing](Images/pcb_3d_.png)

### Schematic
![Schematic](Images/schematic.png)

---

## Features

- ESP32-compatible dual-row header layout
- Dedicated connectors for IR sensor arrays
- Motor driver interface (PWM + direction control)
- Screw terminals for motor connections
- Separate power inputs for battery and regulated 3.3V
- Wide traces for motor current paths
- Clearly labeled silkscreen for easier debugging

---

## Design Overview

### System Architecture

- ESP32 acts as the main controller
- IR sensor arrays provide line detection inputs
- Motor driver module controlled via PWM and direction pins
- External battery input powers motors and system

### Signal Flow

- Sensor inputs → ESP32 GPIO
- ESP32 → Motor driver (PWM + control signals)
- Motor driver → Motors (Left & Right)

---

## Power Design

- Battery input (2S) routed through dedicated power traces
- Separate 3.3V rail for logic-level components
- Common ground shared across all modules
- Wide traces used for motor current paths to reduce voltage drop

---

## PCB Design Highlights

- Organized layout based on functional blocks (sensors, MCU, motors)
- Thick traces for high-current motor lines
- Short routing paths for control signals
- Clearly separated power and signal routing (basic level)
- Connector-based design for modularity

---

## Project Structure


hardware/
├── LFR.kicad_sch
├── LFR.kicad_pcb
└── LFR.kicad_pro

Images/
├── pcb.png
├── pcb_3d.png
├── pcb_3d_.png
└── schematic.png


---

## Learning Outcomes

- Designing a practical robotics PCB from scratch
- Understanding power vs signal routing
- Connector-based modular hardware design
- ESP32 pin mapping and hardware interfacing
- Basic PCB layout optimization

---

## Challenges

- Managing trace width for motor currents
- Routing multiple GPIO signals cleanly
- Maintaining clarity in pin mapping
- Avoiding messy wiring replacement with PCB structure

---

## Limitations

- No dedicated voltage regulation onboard
- No ground plane (can be improved)
- Minimal noise/EMI considerations
- Designed for prototyping, not production

---

## Future Improvements

- Add onboard voltage regulator (buck converter)
- Implement ground plane for better return paths
- Add mounting holes
- Improve trace routing and symmetry
- Add protection circuits (reverse polarity, fuse)

---
