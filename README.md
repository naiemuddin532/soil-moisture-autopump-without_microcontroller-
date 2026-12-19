# Automatic Soil-Moisture-Controlled Plant Watering System (No Microcontroller)

An automatic plant watering system with overflow protection, built only from discrete electronic devices (MOSFETs, a diode, resistors and an LED). It was developed as a group project for **EEE 2104 Electronic Devices Laboratory** at American International University-Bangladesh (AIUB), Fall 2026-27.

## Demo video

Watch the working prototype here: **[Project demo video (Google Drive)](https://drive.google.com/file/d/15vNKuk2z6oaiT7TzDZfF8H65eujoC4WM/view?usp=sharing)**

## What it does

- When the soil is **dry**, the pump turns **on** and waters the plant.
- When the soil is **moist**, the pump turns **off**.
- If water collects in the **drip tray**, a second sensor stops the pump even if the soil probe still reads dry, so the pot does not overflow.

No microcontroller or programming is needed. The whole control loop is a voltage divider driving a MOSFET.

## How it works

1. The soil probe and a series resistor (R1) form a voltage divider. Dry soil has high resistance, so the gate voltage of Q1 is high. Wet soil has low resistance, so the gate voltage is low.
2. When the gate voltage of **Q1 (IRFZ44N)** goes above its threshold, Q1 turns on and the pump runs. A 1N4007 flyback diode (D1) protects Q1 from the pump's voltage spike, and an LED shows that the pump is on.
3. Two **overflow probes** in the tray connect the supply to the gate of **Q2 (2N7000)** through a 10 kΩ resistor. When water bridges the probes, Q2 turns on and pulls the gate of Q1 to ground, so the pump stops.

Gate voltage of Q1:

```
VG = VDD × Rsoil / (R1 + Rsoil)
```

## Circuit diagram

![Circuit diagram](images/circuit.png)

## Components

| Part | Value / type | Role |
|---|---|---|
| Q1 | IRFZ44N MOSFET | Pump switch |
| Q2 | 2N7000 MOSFET | Overflow cut-off |
| R1 | 47 kΩ + 500 kΩ trimmer | Voltage divider, sets the trip point |
| Soil probe | YL-69 fork | Soil sensor |
| D1 | 1N4007 | Flyback diode across the pump |
| LED + resistor | 300 Ω | Pump-on indicator |
| R_water, R_pd | 10 kΩ, 1 MΩ | Overflow probe network |
| Pump | 3–6 V mini submersible pump | Moves water from the jar to the pot |
| Supply | 4 × AA (6 V) | Power |

## Results in short

| Quantity | Simulation (Multisim) | Hardware |
|---|---|---|
| Pump off, drain voltage | 6.00 V | 6.1 V |
| Q1 starts to conduct (gate voltage) | about 3.6 V | about 3.2 V |
| Pump current | 0.60 A | 0.61 A |
| Overflow cut-off (gate voltage) | 0.16 mV | about 0 V |

Other measurements: the sensor stage gave about 1.3 V with a wet probe and 4.6 V with a dry probe, and the pump drew 0.18 A at 4.5 V. The full tables, graphs and discussion are in the report.

## Cost

About **BDT 388** for the prototype (excluding batteries, soil and plants). This is an initial-stage cost from buying single parts. The cost per unit would fall with bulk purchase and a soldered circuit board instead of a breadboard.

## Limitations

- The resistive probe carries DC, so it corrodes over time.
- There is no hysteresis, so the pump speed changes gradually near the trip point.
- The trip point depends on the soil and is set by hand with the trimmer.
- The pump draws 0.61 A, so the AA cells drain quickly.

## Future work

Add hysteresis with two transistors, use a capacitive moisture sensor, add a low-water cut-off in the jar, use solar power, and test over several days with different soils.

## Repository contents

```
.
├── README.md
├── report/        Project report ( PDF)
├── images/        Circuit diagram and prototype photos
├── simulation/    Multisim files
└── video          Demo video (Google Drive link above)
```

## Author

Md. Naiem Uddin, Department of Computer Science and Engineering, AIUB

## Reference

A. S. Sedra and K. C. Smith, *Microelectronic Circuits*, Oxford University Press. The full reference list is in the report.
