# Pi Power Guardian

Pi Power Guardian is a Raspberry Pi power-monitoring board that measures input voltage, current consumption, and power usage in real time. Measurements are sent to the Raspberry Pi over I²C and displayed through a Linux command-line program.

The long-term goal is to create an affordable Raspberry Pi power-management system capable of detecting power problems, recording telemetry, safely shutting down the Pi, and providing temporary backup power.

Revision 1 focuses only on building and validating the power-measurement system.

## Project Status

**Current phase:** Requirements and prototyping

The next milestone is to test an INA260 power-monitoring module with a low-current 5 V load before designing the custom PCB.

## Revision 1 Features

Revision 1 will:

- Measure input voltage
- Measure load current
- Measure power consumption
- Send measurements over I²C
- Display readings through Raspberry Pi OS
- Report basic voltage warnings
- Be validated on a breadboard before PCB design

Revision 1 will not include:

- Battery backup
- Automatic safe shutdown
- Automatic power switching
- A web dashboard
- Remote monitoring
- Storage expansion

These features may be added in future revisions after the measurement system works reliably.

## Target Output

The finished command-line program should display:

```text
$ power-guardian

Voltage:  5.08 V
Current:  1.27 A
Power:    6.45 W
Status:   Normal
```

## System Overview

```text
5 V Power Input
       |
       v
Power-Monitoring Circuit
       |
       +---- I²C Data ----> Raspberry Pi
       |
       v
Monitored 5 V Output
       |
       v
Raspberry Pi or Test Load
```

The load’s power must pass through the monitoring circuit for the board to measure its total current consumption.

During initial development, the circuit will power a low-current test load instead of a Raspberry Pi.

## Planned Hardware

- Raspberry Pi 5
- INA260 power-monitoring IC
- INA260 development module for prototyping
- Custom Raspberry Pi-compatible PCB
- 5 V power input
- Monitored 5 V power output
- I²C connection
- Decoupling capacitor
- Address-selection jumpers
- Measurement test points

The final PCB will be designed to support a target of 5 V at up to 5 A. Connector ratings, copper width, voltage drop, and temperature must be evaluated before fabrication.

## Planned Software

The prototype software will initially be written in Python.

It will:

- Read voltage, current, and power over I²C
- Display measurements with appropriate units
- Update the readings at least once per second
- Report normal and abnormal voltage conditions
- Display an error if the sensor cannot be detected

The software may later be rewritten in C or Rust after the hardware is working reliably.

## Development Plan

1. Define the Revision 1 requirements.
2. Draw the system block diagram.
3. Prototype the circuit with an INA260 module.
4. establish I²C communication with Raspberry Pi OS.
5. Compare the measurements with a multimeter.
6. Test at least three safe 5 V loads.
7. Record measurement error and test results.
8. Create the schematic in KiCad.
9. Design and verify the PCB.
10. Order and assemble the first PCB revision.
11. Test and document the completed board.

## Repository Structure

```text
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
```

## Revision 1 Success Criteria

Revision 1 will be considered successful when it can:

- Measure the voltage of a 5 V load
- Measure the load’s current consumption
- Calculate or report power consumption
- Send measurements to the Pi over I²C
- Display readings using the `power-guardian` command
- Produce repeatable measurements across multiple loads
- Remain within the defined accuracy target
- Detect and report an abnormal voltage condition
- Operate successfully on the custom PCB

## Safety

The Raspberry Pi will not be used as the first test load.

Initial tests will use a known low-current 5 V device. Power will be disconnected before wiring changes, and polarity will be verified before every initial powered test.

The board will not be used unattended until sustained-load and temperature testing has been completed.

## License

A license will be selected before the first public hardware or software release.