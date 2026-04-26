# Battery Workforce Challenge (BWC) – Tridib's Contributions to BMS (Battery Management System) Software team

> **Role:** BWC Software Team Member → Research Assistant → Lab Assistant
> **Lab:** CMHT Lab, McMaster Automotive Resource Centre (MARC)
> **Duration:** September 2024 – April 2026 (20+ months)
> **Software:** MATLAB, Simulink, Simscape Electrical, Simulink Test, StateFlow, NXP Model-Based Design (MBDT) Toolbox S32K3xx and BMS Series.

---

## Overview

This repository documents my contributions to the Battery Workforce Challenge (BWC) BMS Software sub-team at McMaster University. The project focuses on model-based design, system integration, and simulation of a full-scale battery pack for a light-duty EV using the 2026 Chevrolet Blazer EV platform.

---

## Timeline of Contributions

### September 2024 — Onboarding
- Interviewed by Software Manager Primo and BMS Software Team Lead Fiavi and joined the team
- Completed Stateflow and Simulink Onramp courses
- Started learning about Battery Management System architecture
- Installed all required software tools and development environment

---

### October 2024 – November 2024 — Tool Check Deliverable
- Contributed to the Tool Check Deliverable submitted to the EcoCAR competition (BattChallenge Year 2 Deliverable Requirements, section C-4.3)
- Researched, configured software and hardware, and performed Dio (Digital Input/Output) configuration
- Configured 7 of the J8 header pins of the NXP S32K358 board into General Input/Output (GPIO) pins to control a 7-segment display that loops from 0 to 9, incrementing every second
- Implemented a Moore finite state machine in Stateflow with 10 states (0–9), each with a 1-second delay, toggling LED segments a–g to display the corresponding digit using active-high logic
- Added a uint8 data conversion block to maintain data integrity across the finite state machine outputs and the seven-segment display block
- Mapped each LED segment to a unique J8 pin and Dio channel on the NXP S32K358 board (e.g., PTD1, PTD0, PTE10, PTD17, PTD26, PTD27, PTD28)
- Saved all pin and Dio configurations to `testConfig.mex`
- Authored and published the Tool Check Wiki page documenting hardware explanation, pin configuration, Dio configuration, and model-based programming approach

---

### October 2024 – February 2025 — DevOps: CI/CD Pipeline for Model Verification
- Designed and configured a 5-stage GitLab CI pipeline (verify, build, test, package, deploy) for automated Simulink model verification, triggered by commit pushes
- Registered a local GitLab Runner, managed CI/CD variables (e.g., MATLAB_PATH, curl path), and structured parent and child pipeline YAML files per model
- Each child pipeline generates: a Model Advisor report (verify), C code (build), a test report (test), a summary report (package), and a downloadable artifacts ZIP (deploy)
- Configured ISO 26262 Model Advisor checks and generated `iso26262Checks.json` for pipeline use
- Worked closely with Dr. Victor, Dr. Vera, and Fiavi, whose guidance and questions significantly accelerated progress
- Authored the DevOps Model Verification Wiki page documenting GitLab setup, directory structure, pipeline stages, script descriptions, CI/CD variable configuration, and useful MATLAB terminal commands

---

### March 2025 – April 2025 — Simulink Test Learning
- Studied Simulink Test extensively through MathWorks tutorial videos and official documentation
- Met one-on-one with Primo 5+ times to understand the Simulink Test workflows
- Learned the full Simulink Test workflow: creating test harnesses, writing Test Sequence and Test Assessment blocks, running test cases in Test Manager, visualizing outputs in the Simulation Data Inspector, and generating test reports

---

### May 2025 — Simulink Test Wiki Documentation
- Authored the Simulink Test Workflow Wiki page for team-wide documentation
- Documented detailed steps for: creating test harnesses, writing test sequences and assessment blocks using MATLAB action language, using Test Manager to create and run test files (`.mldatx`), linking requirements to test cases for traceability, visualizing system outputs using the Data Inspector, and generating test reports in PDF, DOCX, or ZIP format

---

### June 2025 — Contactor Control Logic
- Completed MATLAB Onramp and revised Stateflow and Simulink Onramp
- Drafted all subsections of the Contactor Control section from the Software Requirements Document as flow charts
- Implemented Contactor Control logic using a MATLAB function
- Visualized input and output signals by generating MATLAB figures for all corresponding logic scenarios
- Work was advised and supervised by Romulo

---

### July 2025 — EV Battery Pack Simulation
- Developed a 105s34p Simscape Electrical EV battery pack model for use in the Battery Disconnect Unit circuit to simulate the full Battery Management System
- Simulated current, voltage, and temperature behaviour at both cell-level and pack-level
- Expanded the existing 14-cell series pack emulator configuration to 105-cell series configuration to represent the real battery pack

---

### August 2025 — Software & Hardware Onboarding Guide + Memory Analysis
- Authored a 308-page internal PowerPoint guide detailing software installation and hardware setup for the custom BMS hardware components:
  - **CMU (Cell Monitoring Unit):** measures cell temperature and voltage and performs cell balancing
  - **BMU (Battery Management Unit):** the controlling unit of the BMS; processes data from all modules, ensures safety, communicates with the VCU, and drives the contactors
  - **BJB (Battery Junction Box):** measures pack current, DC link voltage, DCFC voltage, pack voltage, and isolation resistance between the battery and chassis
  - **Pack Emulator:** simulates a real multi-cell Li-ion battery pack for testing and evaluating NXP BCC ICs and BMS systems
- Added initial analysis of memory consumption (Flash and RAM) for each BMS subsystem: State of Charge, State of Power, Contactor Control, Cell Monitoring Unit, Battery Junction Box, Cell Balancing, Fault Diagnosis, and others

---

### September 2025 — Cell Balancing
- Developed Cell Balancing logic
- Tested and verified that cell balancing activates correctly when required

---

### October 2025 — DC Fast Charging & AC Charging + Safety Certification
- Developed DC Fast Charging and AC Charging system MATLAB functions
- Tested both systems using Simulink Test against software requirements
- Completed **Legacy EV Level 1 High Voltage Safety Certification**

---

### November 2025 — Signal Visualization & Refactoring
- Generated MATLAB figures showcasing correct behaviours of DC fast charging and AC charging systems
- Refactored the plugin charging subsystem: removed dead code, renamed variables for signal source/destination clarity
- Refactored the State of Charge subsystem to reduce memory consumption without changing behaviour:
  - Converted data types from `double` to `single` for all Lookup Tables (LUTs)
  - Converted 105 individual EKF subsystems into a single subsystem using proper For Each subsystem partitioning
  - Successfully transferred all LUTs from `int_sram` to `flash`

---

### December 2025 — Final Memory Consumption Analysis
- Generated the final version of the memory consumption analysis across all 7 BMS subsystems:
  - Battery Monitoring, Battery Balancing, State of Charge, State of Power, Contactor Control, Fault Management, Communication Management
- Results revealed BMS algorithms consume only 0.99% of flash and 9.23% of RAM, with State of Charge alone accounting for 54.03% of flash and 56.72% of RAM usage

---

### January 2026 — Sensor Measurement Logic
- Developed and tested sensor measurement logic, with a focus on validity bits for minimum and maximum cell temperatures and cell voltages
- Implemented fault identification logic for sensor measurement anomalies

---

### February 2026 — Model-in-the-Loop Demonstration
- Developed test cases for previously untested Contactor Control and AC plugin charging requirements
- Organized all Model-in-the-Loop (MiL) requirements with corresponding test case results, descriptions, and test dates
- Presented MiL results to Argonne National Lab Engineer Ajay and Stellantis Engineer David as part of the official MiL demonstration

---

### March 2026 — Vehicle Log Comparison & DTC Integration
- Compared vehicle logs collected by Primo with Contactor Drive System, AC plugin charging, and DC fast plugin charging outputs
- Integrated DTC (Diagnostic Trouble Codes) logic into the main BMS model

---

### April 2026 — Technical Deliverable Submission
- Authored BMS Controller Release Notes
- Converted BMS closed-loop Hardware-in-the-Loop (HiL) simulation output files to the correct format:
  - `.bin` — raw binary image with no metadata
  - `.elf` — Executable and Linkable Format; structured executable containing sections, symbols, and debug information
  - `.blf` — Binary Logging Format; binary compressed version useful for replaying or analyzing in CANalyzer
  - `.asc` — ASCII format; human-readable version useful for manual inspection
- Documented Hardware-in-the-Loop setup overview
- Compiled an Excel file containing all requirements with pass/fail status and test dates for the technical deliverable submission
- Attended 35+ weekly team lead meetings over 9 months to share updates, discuss risks, and develop mitigation strategies

---

## Key Metrics

| Metric | Value |
|---|---|
| Duration | 20+ months |
| Onboarding guide | 308 pages |
| CI/CD pipeline stages | 5 (verify, build, test, package, deploy) |
| BMS subsystems analyzed (memory) | 7 |
| Battery pack configuration | 105s34p |
| Requirements tested (MiL demo) | 100% |
| Unit test cases passed | 95%+ |
| Team lead meetings attended | 35+ |
| Wiki pages authored | 3 |

---

## Supervised By
- **Romulo** — Project Manager
- **Fiavi** — BMS Software Team Lead
- **Primo** — Software Manager
- **Dr. Victor & Dr. Vera** — Faculty Advisors
