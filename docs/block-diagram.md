# Pi Power Guardian Block Diagram

## Revision 1 System

```mermaid
flowchart TD
    SUPPLY["Regulated 5 V Power Supply"]
    SENSOR["INA260 Power Monitor"]
    LOAD["Low-current 5 V Test Load"]
    PI["Raspberry Pi"]
    GROUND["Common Ground"]

    SUPPLY -->|"5 V input"| SENSOR
    SENSOR -->|"Monitored 5 V output"| LOAD
    PI -->|"3.3 V logic power"| SENSOR
    SENSOR <-->|"I²C: SDA and SCL"| PI
    SUPPLY --> GROUND
    LOAD --> GROUND
    PI --> GROUND
```

## Power Path

The positive 5 V supply passes through the INA260 before reaching the load:

```text
5 V supply positive → INA260 VIN+ → INA260 VIN− → load positive
```

This allows the INA260 to measure all current flowing into the load.

The ground connection does not pass through the INA260:

```text
5 V supply ground → load ground
                      |
                      └── Raspberry Pi ground
```

All parts of the system must share a common ground.

## I²C Connections

The INA260 communicates with the Raspberry Pi using I²C:

| Raspberry Pi | INA260 |
| --- | --- |
| 3.3 V | VCC |
| Ground | GND |
| GPIO 2 / Pin 3 | SDA |
| GPIO 3 / Pin 5 | SCL |

The INA260 breakout uses the default I²C address `0x40`.

## Prototype Power Connections

| Source | Destination |
| --- | --- |
| 5 V supply positive | INA260 VIN+ |
| INA260 VIN− | Test-load positive |
| 5 V supply ground | Test-load ground |
| 5 V supply ground | Raspberry Pi ground |

## Important Design Note

The Raspberry Pi will not be the first test load. Initial testing will use a known low-current 5 V device.

The Raspberry Pi’s power must eventually pass through the monitoring circuit for the Guardian to measure its total power consumption. Simply attaching the INA260 to the GPIO header would not measure power entering through the Pi’s USB-C port.