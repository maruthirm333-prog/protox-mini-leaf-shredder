# PROTOX V2.0 – Dual-Mode Mini Leaf Shredder ☀️🍃

**Smart Solar-Assisted Leaf Drying and Automatic Shredding System**

> 🚧 **Status: design and development.** The project is at the engineering design and component-selection stage. The final dimensions, motor ratings, blade geometry, drying performance and automatic transfer mechanism are **yet to be validated through fabrication and testing.** Nothing in this repository is a measured result.

---

## What it is

PROTOX V2.0 is a low-cost engineering prototype designed to process both **fresh green leaves** and **dry fallen leaves**. It combines a solar-assisted drying mechanism with a rotary leaf-cutting mechanism.

- **Fresh green leaves** are dried first using solar heat and forced airflow. Once the required drying condition is reached, they are transferred into the cutting chamber.
- **Dry leaves** bypass the drying section and enter the cutting mechanism directly.

The aim is a compact, affordable and practical machine for agricultural waste management and compost preparation.

## The problem

Dry and wet leaves are commonly collected and discarded or burned. Fresh green leaves contain moisture, which can cause sticking, clogging and extra load in conventional shredding mechanisms. A compact machine that handles both dry and fresh green leaves through the right processing path can reduce manual work and improve agricultural waste management.

## Objectives

- Develop a low-cost mini leaf shredder
- Process both fresh green and dry fallen leaves
- Integrate solar-assisted leaf drying
- Use a 24V DC ventilation fan
- Develop an automatic leaf-transfer mechanism
- Use a rotary cutting mechanism for shredding
- Collect shredded leaves for composting applications
- Develop a compact and easy-to-maintain prototype

---

## How it works

### Mode 1: dry leaves

1. Dry leaves enter through the direct-feed inlet
2. Leaves bypass the drying section
3. Leaves enter the cutting chamber
4. The rotating blades shred the leaves
5. Shredded material exits through the output chute

### Mode 2: fresh green leaves

1. Fresh green leaves enter the solar drying tray
2. Sunlight heats the air inside the drying chamber
3. A 24V DC fan circulates warm air
4. Moisture evaporates from the leaves
5. Humid air escapes through the exhaust outlet
6. The drying condition is monitored
7. The automatic transfer gate releases the dried leaves
8. Leaves enter the cutting chamber
9. Rotary blades shred the leaves
10. Shredded leaves are collected

---

## System architecture

| Section | Parts |
|---------|-------|
| **A. Solar drying** | Transparent solar cover, black heat-absorbing sheet, perforated metal leaf tray, 24V DC ventilation fan, moist-air exhaust outlet, temperature monitoring |
| **B. Leaf cutting** | Plastic drum (outer body), metal cutting chamber and protective liner, steel rotating shaft, cutting blade assembly, pillow-block bearings, DC motor, motor and shaft pulleys, V-belt transmission, output collection chute |
| **C. Automatic transfer** | Transfer gate, actuator, temperature and humidity monitoring, control system |

Full part list: [components/component-list.md](components/component-list.md)

## Power

The proposed system uses a **24V DC** architecture:

- 24V DC supply for the fan
- 24V DC motor drive, subject to final motor selection
- A controller for monitoring and automation
- Suitable protection for the electrical circuits

Solar energy is the primary heat source for the drying section.

---

## Safety requirements (design)

- The cutting rotor must be fully enclosed
- The cutting chamber must have suitable metal protection
- The plastic drum must not support the cutting shaft or exposed blades
- All pulleys and belts must have protective guards
- The maintenance door must have a safety interlock
- The machine must have an emergency stop
- Solar drying temperature must be monitored
- Airflow failure must stop any optional heating system
- All mechanical and electrical systems must be inspected before operation

## Development stages

1. Initial concept and design
2. Plastic drum selection and measurement
3. Drum preparation and internal partition
4. Cutting chamber fabrication
5. Shaft and blade assembly
6. Bearing installation
7. Motor and pulley assembly
8. V-belt connection
9. Solar drying module construction
10. Automatic transfer mechanism
11. Electrical connections and control system
12. Final assembly and testing

## Expected outcomes

- A compact dual-mode leaf-processing prototype
- Direct shredding of dry fallen leaves
- Solar-assisted drying of fresh green leaves
- Automatic transfer of dried leaves into the cutter
- Collection of shredded leaf material
- Potential application in compost preparation and agricultural waste management

## Future improvements

- Improved solar drying efficiency
- Automatic moisture-based transfer control
- Better cutting performance
- Improved motor protection
- Processing-capacity measurement
- Compact product enclosure
- Performance optimization

---

## Project information

| | |
|---|---|
| **Category** | Agricultural waste management |
| **Power architecture** | 24V DC |
| **Drying method** | Solar-assisted forced-air drying |
| **Cutting mechanism** | Rotary blade system |
| **Development approach** | Build from scratch |
| **charge is 2k **| 
## Repository contents

```
protox-mini-leaf-shredder/
├── README.md
├── components/component-list.md      ← parts list (ratings to be recorded)
├── testing/test-results.md           ← test log (not started)
└── documentation/project-report.md   ← full project document
```

Design drawings, photos and controller code will be added as they are produced.

---

**PROTOX – Smart. Simple. Sustainable.**
*Engineering solutions for practical problems.*
