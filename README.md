# AM Radio 3 – ECEN 404 Senior Design Project

**Texas A&M University | Electrical & Computer Engineering | ECEN 403/404**

Project Overview

AM Radio 3 is a senior design capstone project developed as part of Texas A&M University's Electrical and Computer Engineering program. The project focuses on the design, development, integration, and testing of an AM radio system through the collaboration of multiple electrical and computer engineering subsystems.
The project incorporates RF circuit design, power distribution, digital signal processing, FPGA development, PCB design, and software development to create an integrated radio system.
The repository contains the hardware designs, FPGA source code, Python software, engineering documentation, presentations, and verification procedures developed throughout the project.

System Architecture

The AM Radio 3 system is composed of several interconnected subsystems responsible for signal reception and processing, power management, and system control.

1. RF Front-End
2. Voltage-Controlled Local Oscillator (LO)
3. Power Distribution
4. Power Source Switching and Fan Controller (PSSC)
5. FPGA and Digital Signal Processing
6. Python GUI

Repository Structure

| Directory / File | Description |
|---|---|
| `Austin-Power_Distribution/` | Power Distribution subsystem hardware and design files. |
| `FPGA_Verilog_Code/Program_With_Envelope/` | FPGA Verilog source code, including envelope processing functionality. |
| `Presentations_403/` | ECEN 403 design presentations and project progress documentation. |
| `Presentations_404/` | ECEN 404 final design presentations and project updates. |
| `RF_Design_Documents/` | RF subsystem design documentation and associated files. |
| `RF_FrontEnd_Schematic_Old_PDF/` | Previous RF front-end schematic documentation. |
| `Relevant_Python_Code/` | Python GUI and supporting software. |
| `Reports_and_Procedures/` | Engineering reports, system documentation, and verification procedures. |
| `Fan_Driver.zip` | Fan driver PCB design files. |
| `VCO_Board.zip` | Voltage-Controlled Oscillator PCB design files. |
| `Old_RF_FrontEnd_Files.zip` | Previous RF front-end design files. |

Hardware and Software

**Hardware**
- Arty S7 FPGA Development Board
- Custom Power Distribution PCB
- Power Source Switching and Fan Controller PCB
- RF Front-End Circuitry
- Voltage-Controlled Oscillator PCB
- MOSFET-based fan driver circuitry
- Internal battery and external AC power interface

**Software and Development Tools**
- Verilog HDL
- Python
- FPGA development and programming tools
- PCB design and schematic development tools

Verification and Validation

System verification and validation were performed throughout the development process to evaluate subsystem functionality and overall system integration.

Testing included:
- PCB visual inspection and electrical continuity checks.
- Power source switching verification across Battery, Wall Outlet, and OFF modes.
- Power delivery and voltage regulation testing.
- Power supply ripple and noise evaluation.
- FPGA and MOSFET fan controller operation.
- Battery power path comparison between direct and indirect connections to the Power Distribution PCB.
- System-level functional testing and integration.

Detailed test procedures, acceptance criteria, and engineering results are available in the `Reports_and_Procedures/` directory.

Engineering Documentation

This repository includes project documentation developed throughout ECEN 403 and ECEN 404, including:
- System and subsystem design documentation.
- Functional System Requirements (FSR).
- Interface Control Documentation (ICD).
- Verification and validation procedures.
- Engineering design reports.
- Project presentations and final documentation.

Project Background

This project was originally assigned under the PLL-3 designation during the initial stages of ECEN 403. Approximately eight weeks into the course, the team transitioned to the AM Radio 3 project.

References to PLL-3 in legacy documentation and design files may therefore be disregarded when reviewing the completed AM Radio 3 project. All applicable AM Radio 3 development progress and final subsystem documentation are included in this repository.

Academic Information

**Course:** ECEN 403 / ECEN 404 – Electrical Engineering Design Laboratory  
**University:** Texas A&M University  
**Department:** Electrical & Computer Engineering  
**Project:** AM Radio 3

---

*This repository serves as a consolidated archive of the hardware designs, software implementations, engineering documentation, and verification procedures developed during the AM Radio 3 senior design project.*
