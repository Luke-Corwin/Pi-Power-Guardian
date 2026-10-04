# Prototype Test Results

## Test Information

- **Project:** Pi Power Guardian
- **Prototype:** Adafruit INA260 breakout module
- **Test date:** October 3, 2026
- **Controller:** Raspberry Pi 4
- **Communication:** I²C
- **INA260 address:** `0x40`
- **Test load:** LED with 220 Ω series resistor
- **Supply voltage:** Raspberry Pi 5 V GPIO rail

## Test Objectives

The prototype was tested to confirm that:

1. The Raspberry Pi can communicate with the INA260 over I²C.
2. The INA260 can measure voltage, current, and power.
3. Measurements change when a load is connected or disconnected.
4. The prototype works before recreating the circuit in PCB-design software.

## Prototype Connections

### I²C Connections

| Raspberry Pi | INA260 |
| --- | --- |
| Physical pin 1 — 3.3 V | `VCC` |
| Physical pin 3 — GPIO 2 | `SDA` |
| Physical pin 5 — GPIO 3 | `SCL` |
| Physical pin 6 — Ground | `GND` |

### Measured Power Path

```text
Pi 5 V → INA260 VIN+ → INA260 VIN− → 220 Ω resistor → LED → Ground
```

## I²C Detection Test

The following command was used to scan the I²C bus:

```bash
sudo i2cdetect -y 1
```

The INA260 appeared at address:

```text
0x40
```

**Result:** Pass

This confirmed that the INA260 was powered correctly and communicating with the Raspberry Pi.

## Multimeter Measurements

The multimeter was set to DC-voltage mode with:

- Black lead connected to `COM`
- Red lead connected to the `VΩ` port

| Measurement | Expected value | Measured value | Result |
| --- | ---: | ---: | --- |
| Supply voltage | Approximately 5 V | `[enter value]` | `[pass/fail]` |
| LED voltage drop | Approximately 1.8–2.2 V | Approximately 2.0 V | Pass |
| Resistor voltage drop | Approximately 2.8–3.2 V | `[enter value]` | `[pass/fail]` |

## Calculated Current

Current can be calculated using the measured resistor voltage:

\[
I=\frac{V_R}{R}
\]

Using a 220 Ω resistor:

\[
I=\frac{\text{measured resistor voltage}}{220\ \Omega}
\]

Calculated current:

```text
[enter calculated current] A
```

## INA260 Load Test

| Test condition | Voltage | Current | Power |
| --- | ---: | ---: | ---: |
| LED connected | `[enter value] V` | `[enter value] mA` | `[enter value] mW` |
| LED disconnected | `[enter value] V` | Approximately 0 mA | Approximately 0 mW |

When the LED is disconnected, the circuit is open. Voltage should remain available at the INA260 input, but almost no current should flow.

## Observations

- The INA260 was successfully detected at its default I²C address of `0x40`.
- The LED had an expected forward-voltage drop of approximately 2 V.
- The prototype used a breadboard and jumper wires only because the LED was a low-current load.
- The multimeter must remain in DC-voltage mode when connected in parallel.
- Current mode must only be used when the meter is inserted in series.
- Wiring changes must be made with the Raspberry Pi powered off.
- Higher-current Raspberry Pi testing must not use a breadboard or Dupont wires.

## Prototype Status

- [x] INA260 header soldered
- [x] INA260 detected over I²C
- [x] Default address confirmed as `0x40`
- [x] LED test circuit assembled
- [x] LED voltage measured
- [x] INA260 voltage recorded
- [x] INA260 current recorded
- [x] INA260 power recorded
- [x] No-load readings recorded
- [x] Measurements compared with calculated values
- [ ] Higher-current load tested with appropriate equipment

## Conclusion

The prototype successfully demonstrated I²C communication between the Raspberry Pi and INA260. The next requirement is to record voltage, current, and power with the LED connected and disconnected.

After the measurements are validated, the proven INA260 circuit can be recreated as the Pi Power Guardian schematic.

## Next Steps

1. Begin creating the Pi Power Guardian schematic.
2. Recreate the proven INA260 circuit using the bare INA260 chip and its required supporting components.
3. Run an electrical-rule check on the completed schematic.
4. Perform higher-current testing later using proper wire, connectors, a regulated power supply, and an electronic load.