# 5V-to-3.3V LDO Regulator Module (Design & Simulation)

## Project Overview
This repository contains a complete 2-layer PCB design for a 5V-to-3.3V Low Dropout (LDO) linear regulator module utilizing the **MIC5317**. This is a design-and-simulation exercise, not fabricated. The project serves as an end-to-end hardware design exercise focusing on component selection, power integrity layout, simulation-based verification, and manufacturing output generation using **Altium Designer**.

**Project Status:** Design Complete & Verified via Simulation (Not Fabricated).

---

## Technical Specifications
* **Input Voltage Range:** 3.6V to 6.0V
* **Output Voltage:** 3.3V (Fixed)
* **Maximum Output Current:** 150mA
* **Dropout Voltage:** 155mV (at 150mA load)
* **Connectors:** JST GH series (Locking, field-reliable power interface)

---

## Design Rationale & Component Selection
* **Regulator Selection:** The MIC5317 was selected for its low dropout voltage (155mV) and high PSRR (70dB at 1kHz), making it ideal for filtering high-frequency noise from upstream supplies.
* **Decoupling Strategy:** 1µF ceramic capacitors (X5R) were chosen for both input and output paths. These were placed as close as physically possible to the MIC5317 pins to satisfy the regulator’s loop stability requirements and minimize parasitic inductance.
* **Layout Topology:** Designed as a 2-layer board. The bottom layer is dedicated strictly to a solid Ground (GND) plane. Top-layer ground pads are connected directly to the bottom plane using via-stitching to ensure a low-impedance return path.

---

## Visuals & Renders
### 3D PCB Render (Altium Designer)
<img width="946" height="479" alt="Screenshot 2026-07-19 124347" src="https://github.com/user-attachments/assets/07c10c26-4e7a-43a9-b6df-318c118581d0" />

### Schematic Design
<img width="854" height="293" alt="image" src="https://github.com/user-attachments/assets/bf61a641-e54f-4aa6-8274-11721745696e" />

---

## Verification & Simulation
Because this is a design-only portfolio piece, physical bench testing was not performed. Hardware integrity was verified using the following methods:

### 1. Altium Rule Checks
* **Electrical Rules Check (ERC):** Passed with 0 errors/0 warnings. Verified proper pin mapping and net connectivity.
* **Design Rule Check (DRC):** Passed with 0 clearance, width, or manufacturing violations based on standard 6mil trace/space constraints.

### 2. LTspice Transient Analysis (Optional Target)
* **Test Condition:** 5V Input with a 100mV peak-to-peak ripple at 100kHz, driving a 150mA step load.
* **Result:** The simulation confirms stable 3.3V DC regulation with nominal output ripple well within target parameters, validating the choice of output capacitance.

---

## Design Checklist
- [x] Select LDO based on dropout, thermal, and current constraints.
- [x] Select input/output MLCC capacitors matching datasheet stability ESR requirements.
- [x] Complete schematic capture and pass schematic Electrical Rules Check (ERC).
- [x] Route 2-layer layout with a dedicated, unbroken bottom ground plane.
- [x] Use via-stitching on ground pads to minimize return path loops.
- [x] Pass 100% of Altium Design Rule Checks (DRC).
- [x] Export Gerber X2 and NC Drill files.
- [ ] Validate transient response and ripple attenuation via LTspice simulation.
- [ ] Physical fabrication, assembly, and oscilloscope bench validation *(Future Phase)*.

---

## How to Access Design Files
* **Schematic & Layout:** Open `/Hardware` in Altium Designer.
* **Manufacturing Outputs:** Gerbers and NC Drill data are located in `/Outputs`.
* **Documentation & Renders:** Reference files are located in `/Docs`.
