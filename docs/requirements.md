Pi Power Guardian Revision 1 Requirements

1. Purpose

Pi Power Guardian Revision 1 will measure the electrical power supplied to a Raspberry Pi or 5 V test load. It will report input voltage, current consumption, and calculated power to Raspberry Pi OS over I²C.

Revision 1 is a measurement and telemetry prototype. Its purpose is to prove the sensing circuit, validate measurement accuracy, and establish a working hardware and software foundation before adding power-control features.

2. Scope

2.1 Included in Revision 1

Input-voltage measurement

Load-current measurement

Power measurement or calculation

I²C communication with a Raspberry Pi

Linux command-line output

Basic abnormal-voltage status reporting

Breadboard validation before PCB design

Custom schematic and PCB design after prototype validation

Documented accuracy testing against a multimeter

2.2 Excluded from Revision 1

Battery or supercapacitor backup power

Automatic safe shutdown

Automatic power switching

Power-loss ride-through

USB Power Delivery negotiation

Storage expansion

Fan control

Web or mobile dashboard

Cloud connectivity

Remote monitoring

Excluded features may be considered for future revisions after Revision 1 is complete.

3. Electrical Requirements

Requirement

Revision 1 target

Nominal monitored voltage

5 V DC

Final design current

Up to 5 A continuous

Final design power

Up to 25 W

Measurement location

High side of the load's 5 V power path

Initial prototype load

Known low-current 5 V device

Measurement device

INA260 or functionally equivalent I²C power monitor

Sensor logic supply

Compatible with Raspberry Pi 3.3 V logic

Communication interface

I²C

The final current rating is a design target, not permission to begin testing at 5 A. Prototype testing must progress from low-current loads to higher-current loads only after the circuit has been checked and validated.

4. Measurement Requirements

The system shall provide the following measurements:

Bus voltage in volts

Load current in amperes

Load power in watts

The initial software shall update the displayed measurements at least once per second.

Measurements shall remain stable and repeatable under a constant load. The prototype shall be compared against a multimeter across at least three different test loads.

4.1 Initial Accuracy Target

For the prototype, reported voltage and current should remain within 5% of the reference measurement across the documented test range.

The final accuracy target may be tightened after the prototype's real performance has been measured.

5. Communication Requirements

The power monitor shall communicate with the Raspberry Pi using I²C.

The system shall use Raspberry Pi GPIO 2 for SDA and GPIO 3 for SCL.

The I²C device address shall be documented.

Address-selection connections shall be documented in the schematic.

The software shall report a clear error if the sensor cannot be detected or read.

The final board shall not place unnecessary pull-up resistors on the I²C bus without considering pull-ups already present elsewhere in the system.

6. Software Requirements

The Revision 1 software shall provide a command named or invoked as:

power-guardian

The command shall display:

Voltage:  5.08 V
Current:  1.27 A
Power:    6.45 W
Status:   Normal

The program shall:

Read voltage, current, and power over I²C

Display values with units

Update at least once per second when running continuously

Identify a normal or abnormal voltage condition

Handle a missing or unresponsive sensor without crashing silently

Keep hardware-specific constants documented in the source code

Python will be used for the initial prototype. A later C or Rust implementation is optional and is not required for Revision 1 completion.

7. Status Requirements

Revision 1 shall support at least these states:

Status

Meaning

Normal

Measured voltage is within the validated operating range

Warning

Measured voltage is outside the validated normal range

Sensor Error

The monitoring device cannot be detected or read

The exact normal and warning thresholds shall be selected after prototype testing. Thresholds shall not be chosen solely from unverified assumptions.

8. Prototype Requirements

Before the custom PCB is designed, the project shall demonstrate:

Correct sensor power and grounding

Successful I²C device detection

Successful voltage measurement

Successful current measurement

Successful power measurement

Command-line output from Raspberry Pi OS

Comparison with a multimeter

Testing with at least three known 5 V loads

Recorded measurement differences and percentage error

The Raspberry Pi shall not be used as the first powered load. Initial tests shall use a lower-current device.

9. PCB Requirements

The custom PCB shall include:

INA260 or the monitoring device selected after prototyping

Required decoupling components

Raspberry Pi-compatible I²C connections

Clearly labeled power input and monitored power output

Clearly labeled polarity

Test points for power, ground, SDA, and SCL

Address-selection configuration

Accessible alert output if supported by the selected monitor

Mounting holes or another documented mounting method

Silkscreen labels for major connectors and signals

The PCB design shall:

Use copper widths or copper pours appropriate for the final current target

Minimize resistance and voltage drop in the monitored power path

Keep high-current routing separate from sensitive signal routing where practical

Place the decoupling capacitor close to the monitoring IC

Pass KiCad electrical-rule checking

Pass KiCad design-rule checking

Be visually reviewed before fabrication

10. Test and Documentation Requirements

The project shall record the following for every validation load:

Test field

Description

Load

Device or resistance used for the test

Reference voltage

Voltage measured by the multimeter

Guardian voltage

Voltage reported by the project

Reference current

Current measured by the reference instrument

Guardian current

Current reported by the project

Calculated error

Difference between reference and reported values

Test result

Pass, fail, or requires investigation

The repository shall include:

Revision 1 requirements

System block diagram

Prototype wiring documentation

Bill of materials

KiCad schematic and PCB files

Software source code

Test procedure

Test results

Photographs of the prototype and assembled PCB

Known limitations

11. Safety Requirements

Power shall be disconnected before wiring changes.

Polarity shall be verified before every initial powered test.

Initial testing shall use a current-limited supply or known low-current load when available.

Exposed conductors shall be prevented from shorting together.

The project shall not exceed the voltage, current, or power ratings of any component, connector, wire, trace, or test instrument.

The Raspberry Pi shall only be connected after low-current prototype tests pass.

The board shall not be treated as safe for unattended operation until thermal and sustained-load testing has been completed.

12. Revision 1 Completion Criteria

Revision 1 is complete when:

The breadboard prototype measures voltage, current, and power successfully.

Measurements meet the initial accuracy target across at least three test loads.

Raspberry Pi OS reads the sensor through I²C reliably.

The power-guardian command displays measurements and status clearly.

Abnormal voltage and sensor-error behavior have been demonstrated.

The KiCad schematic and PCB pass their respective rule checks.

The fabricated board operates successfully under the documented test conditions.

The repository contains sufficient instructions for another person to understand and reproduce the project.