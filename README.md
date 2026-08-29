Pi Power Guardian

Pi Power Guardian is a Raspberry Pi power-monitoring board designed to measure input voltage, current, and power consumption in real time. Measurement data is sent to the Raspberry Pi over I²C and displayed through a simple Linux command-line program.

The long-term goal is to create an affordable Raspberry Pi power-management system that can detect power problems, record useful telemetry, and eventually support safe shutdown and short-term backup power. Revision 1 focuses only on building and validating the measurement system.

Project Status

Current phase: Requirements and breadboard prototyping

The Revision 1 scope has been defined. The next milestone is to test the measurement circuit with an INA260 development module and a low-power 5 V load before designing the custom PCB.

Revision 1 Goals

Revision 1 will:

Measure input voltage

Measure current consumption

Calculate power consumption

Send measurements to the Raspberry Pi over I²C

Display measurements through a Linux command-line program

Report a basic status based on measured voltage

Be tested on a breadboard before PCB fabrication

Revision 1 will not include:

Battery backup

Automatic safe shutdown

Power-loss ride-through

Storage expansion

A web dashboard

Remote monitoring

These features may be considered for later revisions after the measurement system has been validated.

Target Output

The completed command-line program should provide output similar to:

$ power-guardian

Voltage:  5.08 V
Current:  1.27 A
Power:    6.45 W
Status:   Normal

System Overview

5 V Power Input
       |
       v
Power-Monitoring Circuit
       |
       +---- Voltage, current, and power data ---- I²C ----> Raspberry Pi
       |
       v
Monitored 5 V Output
       |
       v
Raspberry Pi or Test Load

The load's power must pass through the monitoring circuit for total current consumption to be measured. During initial development, the circuit will power a low-current test load instead of the Raspberry Pi.

Planned Hardware

Raspberry Pi 5

INA260 current, voltage, and power monitor

INA260 development module for prototyping

Custom Raspberry Pi-compatible PCB

5 V power input and monitored output connections

I²C connection to the Raspberry Pi

Decoupling capacitor

Address-selection jumpers

Measurement and communication test points

The final PCB must safely support the Raspberry Pi 5's expected power requirements. Connector selection, copper width, temperature rise, and voltage drop will be evaluated before the board is fabricated.

Planned Software

The initial software will be written in Python to validate I²C communication and measurement accuracy quickly. It will:

Read voltage, current, and power measurements

Format values with appropriate units

Display a basic system status

Handle communication errors clearly

A later version may be rewritten in C or Rust after the hardware is working reliably.

Development Plan

Define and document the Revision 1 requirements.

Draw the initial system block diagram.

Prototype the circuit using an INA260 development module.

Read measurements from Raspberry Pi OS over I²C.

Compare measurements against a multimeter.

Test several safe 5 V loads and record measurement error.

Create the schematic in KiCad.

Design the PCB and verify its high-current power path.

Run electrical- and design-rule checks.

Order, assemble, and test the first PCB revision.

Repository Structure

Pi-Power-Guardian/
├── README.md
├── docs/
│   ├── requirements.md
│   ├── block-diagram.md
│   └── test-plan.md
├── hardware/
│   ├── schematic/
│   └── pcb/
├── software/
└── images/

Success Criteria

Revision 1 will be considered successful when it can:

Measure a 5 V load without interrupting normal operation

Report voltage, current, and power over I²C

Display the readings through the power-guardian command

Produce repeatable measurements across multiple test loads

Remain within the accuracy target defined in the requirements

Detect and report an abnormal voltage condition

Safety

The Raspberry Pi will not be used as the first test load. Initial testing will begin with a current-limited supply or a known low-current 5 V device. Power will be disconnected before wiring changes, polarity will be checked before every powered test, and measurements will be verified before progressing to higher-current loads.

License

A license will be selected before the first public hardware or software release.
