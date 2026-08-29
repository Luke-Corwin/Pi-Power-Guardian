# Pi Power Guardian Revision 1 Requirements

## 1. Purpose

Pi Power Guardian Revision 1 will measure the electrical power supplied to a Raspberry Pi or another 5 V load.

The system will measure voltage, current, and power, then report those measurements to Raspberry Pi OS over I²C.

Revision 1 is intended to validate the measurement circuit before advanced power-management features are added.

## 2. Project Scope

### Included in Revision 1

- Input-voltage measurement
- Load-current measurement
- Power measurement or calculation
- I²C communication
- Linux command-line output
- Basic abnormal-voltage reporting
- Breadboard prototyping
- Measurement comparison against a multimeter
- KiCad schematic design
- Custom PCB design and testing

### Excluded from Revision 1

- Battery or supercapacitor backup
- Automatic safe shutdown
- Automatic power switching
- Power-loss ride-through
- USB Power Delivery negotiation
- Storage expansion
- Fan control
- Web dashboards
- Cloud connectivity
- Remote monitoring

Excluded features may be considered for later revisions.

## 3. Electrical Requirements

| Requirement | Revision 1 Target |
| --- | --- |
| Nominal monitored voltage | 5 V DC |
| Final current target | Up to 5 A |
| Final power target | Up to 25 W |
| Measurement position | High side of the 5 V power path |
| Prototype load | Known low-current 5 V device |
| Measurement device | INA260 or equivalent |
| Logic level | Compatible with Raspberry Pi 3.3 V logic |
| Communication interface | I²C |

The 5 A value is a final design target. Initial tests must begin with low-current loads.

## 4. Measurement Requirements

The system shall report:

- Bus voltage in volts
- Load current in amperes
- Load power in watts

Measurements shall update at least once per second.

Measurements shall remain stable under a constant load.

The prototype shall be compared against a multimeter using at least three different 5 V loads.

### Initial Accuracy Target

Reported voltage and current should remain within **5% of the reference measurement** across the documented prototype test range.

The accuracy requirement may be tightened after the prototype has been tested.

## 5. Communication Requirements

- The power monitor shall communicate through I²C.
- Raspberry Pi GPIO 2 shall be used for SDA.
- Raspberry Pi GPIO 3 shall be used for SCL.
- The sensor’s I²C address shall be documented.
- Address-selection connections shall be documented.
- The software shall report an error if the sensor cannot be detected.
- Any required I²C pull-up resistors shall be documented.
- Existing pull-up resistors shall be considered before additional ones are installed.

## 6. Software Requirements

The software shall provide a command named:

```text
power-guardian
```

The command shall display output similar to:

```text
Voltage:  5.08 V
Current:  1.27 A
Power:    6.45 W
Status:   Normal
```

The program shall:

- Read voltage, current, and power over I²C
- Display values with appropriate units
- Update at least once per second
- Identify normal and abnormal voltage conditions
- Handle a missing or unresponsive sensor
- Display understandable error messages
- Document important hardware constants in the source code

Python will be used for the initial prototype.

A C or Rust version is optional and is not required to complete Revision 1.

## 7. System Status Requirements

Revision 1 shall support at least three statuses:

| Status | Meaning |
| --- | --- |
| `Normal` | Voltage is within the validated normal range |
| `Warning` | Voltage is outside the validated normal range |
| `Sensor Error` | The sensor cannot be detected or read |

The exact voltage thresholds shall be selected after prototype testing.

## 8. Prototype Requirements

Before PCB design begins, the prototype shall demonstrate:

- Correct sensor power and grounding
- Successful I²C device detection
- Successful voltage measurement
- Successful current measurement
- Successful power measurement
- Command-line output through Raspberry Pi OS
- Comparison against a multimeter
- Testing with at least three known 5 V loads
- Recorded measurement error

The Raspberry Pi shall not be used as the first powered test load.

## 9. PCB Requirements

The custom PCB shall include:

- INA260 or the power monitor selected after prototyping
- Required decoupling components
- Raspberry Pi-compatible I²C connections
- Clearly labeled power input
- Clearly labeled monitored power output
- Clearly labeled polarity
- Test points for power and ground
- Test points for SDA and SCL
- Address-selection connections
- An accessible alert output if supported
- Mounting holes
- Silkscreen labels for major connections

The PCB shall:

- Use copper widths or pours appropriate for the target current
- Minimize voltage drop through the power path
- Separate high-current routing from sensitive signals where practical
- Place decoupling capacitors close to the monitoring IC
- Pass KiCad electrical-rule checking
- Pass KiCad design-rule checking
- Be visually reviewed before fabrication

## 10. Testing Requirements

Every validation test shall record:

| Test Field | Description |
| --- | --- |
| Load | Device used during the test |
| Reference voltage | Voltage measured by the multimeter |
| Guardian voltage | Voltage reported by the project |
| Reference current | Current measured by the reference instrument |
| Guardian current | Current reported by the project |
| Measurement error | Difference between the measurements |
| Test result | Pass, fail, or requires investigation |

The project shall include tests for:

- No-load behavior
- Low-current operation
- Multiple load levels
- Repeatability
- Sensor disconnection
- Abnormal voltage reporting
- Sustained operation
- PCB temperature at higher loads

## 11. Documentation Requirements

The repository shall eventually contain:

- Revision 1 requirements
- System block diagram
- Prototype wiring diagram
- Bill of materials
- KiCad schematic
- KiCad PCB files
- Software source code
- Test procedure
- Test results
- Prototype photographs
- Completed PCB photographs
- Known limitations
- Build and usage instructions

## 12. Safety Requirements

- Disconnect power before changing wiring.
- Verify polarity before every initial powered test.
- Begin with a known low-current load.
- Use a current-limited supply when available.
- Prevent exposed conductors from shorting.
- Do not exceed any component’s voltage or current rating.
- Do not exceed the ratings of connectors, wires, traces, or test equipment.
- Connect the Raspberry Pi only after low-current tests pass.
- Do not use the board unattended before sustained-load testing is complete.

## 13. Revision 1 Completion Criteria

Revision 1 is complete when:

- The prototype measures voltage, current, and power.
- Measurements meet the initial accuracy target.
- At least three different loads have been tested.
- Raspberry Pi OS reads the sensor reliably over I²C.
- The `power-guardian` command displays measurements and system status.
- Warning and sensor-error behavior have been demonstrated.
- The KiCad schematic passes electrical-rule checking.
- The PCB passes design-rule checking.
- The fabricated board operates under the documented test conditions.
- The repository contains enough information for another person to understand and reproduce the project.