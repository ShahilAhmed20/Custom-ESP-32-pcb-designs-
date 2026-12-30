# Custom ESP32 Board

This repository contains the schematic for a custom ESP32 board with USB-to-UART communication, USB power and external 5 V input, 3.3 V regulation, reset/user buttons, status LEDs, and 17-pin ESP32 headers.

- **Schematic:** [ESP_32_Schematics.pdf](ESP_32_Schematics.pdf)
- **Board version:** V1.0
- **Schematic version:** Schematic1
- **License:** [MIT License](LICENSE)

## Project Features

- ESP32 2.4 GHz wireless module
- CP2102N USB-to-UART bridge
- AMS1117 3.3 V regulator
- USB 5 V and external 5 V input
- Automatic/managed UART DTR/RTS handling
- Reset and boot/user buttons
- Power and user LEDs
- GPIO and power connectors

## Bill of Materials

Values and part numbers are taken from the supplied schematic. **Not specified** means the value was not printed on the schematic. Optional LCSC links are for locating parts with equivalent specifications; confirm footprint, package, electrical ratings, and pinout before ordering.

| Ref(s) | Component | Value / specification | Qty | Schematic / manufacturer part number | Optional LCSC search |
|---|---|---|---:|---|---|
| U1 | USB-to-UART bridge IC | CP2102N, QFN-28 | 1 | CP2102N-A02-GQFN28R | [Search LCSC](https://www.lcsc.com/search?q=CP2102N-A02-GQFN28R) |
| U2 | ESP32 module | 38-pin 2.4 GHz ESP32 module | 1 | Not specified | [Search LCSC](https://www.lcsc.com/search?q=ESP32%2038%20pin%20module) |
| U3 | LED | 0805, red, schematic markings show SF-Red | 1 | GBG-S270KGKT / 0805 SF-Red | [Search LCSC](https://www.lcsc.com/search?q=0805%20red%20LED) |
| U4 | Linear voltage regulator | 3.3 V output | 1 | AMS1117-3.3 | [Search LCSC](https://www.lcsc.com/search?q=AMS1117-3.3) |
| U5 | LED | 0805, green, based on PCB markings | 1 | Not specified | [Search LCSC](https://www.lcsc.com/search?q=0805%20green%20LED) |
| J1, J2 | 17-pin headers / connectors | 17 positions, 2.54 mm C60D30 family | 2 | X6511WV-17H-C60D30 | [Search LCSC](https://www.lcsc.com/search?q=X6511WV-17H-C60D30) |
| J3 | USB connector | Micro-USB receptacle | 1 | 1050170001 | [Search LCSC](https://www.lcsc.com/search?q=1050170001) |
| J4 | 3-pin input connector | 3 positions | 1 | B-2101S03P-A110 | [Search LCSC](https://www.lcsc.com/search?q=B-2101S03P-A110) |
| J5 | 2-pin connector | 2 positions, 2.54 mm pitch type | 1 | DZ127R-11-02-25 | [Search LCSC](https://www.lcsc.com/search?q=DZ127R-11-02-25) |
| SW1, SW2 | Tactile reset/user switch | 6 mm, 50 gf, surface mount | 2 | PTS645SH50SMTR92LFS | [Search LCSC](https://www.lcsc.com/search?q=PTS645SH50SMTR92LFS) |
| D1, D2, D3 | TVS / ESD protection diode | 5 V standoff, unidirectional type indicated by LESD naming | 3 | LESD5D5.0CT1G | [Search LCSC](https://www.lcsc.com/search?q=LESD5D5.0CT1G) |
| Q1, Q2 | NPN switching transistor | SS8050, 120-200 hFE range shown | 2 | SS8050-G | [Search LCSC](https://www.lcsc.com/search?q=SS8050-G) |
| Q3, Q4 | N-channel MOSFET | Logic-level switching | 2 | 2N7002T-7-F | [Search LCSC](https://www.lcsc.com/search?q=2N7002T-7-F) |
| R1, R2 | Resistor | 0 Ω | 2 | Not specified | [Search LCSC](https://www.lcsc.com/search?q=0Ohm%200805%20resistor) |
| R3, R4, R5, R6, R14 | Resistor | 10 kΩ | 5 | Not specified | [Search LCSC](https://www.lcsc.com/search?q=10kOhm%20resistor) |
| R7 | Resistor | 22.1 kΩ | 1 | Not specified | [Search LCSC](https://www.lcsc.com/search?q=22.1kOhm%20resistor) |
| R8 | Resistor | 47.5 kΩ | 1 | Not specified | [Search LCSC](https://www.lcsc.com/search?q=47.5kOhm%20resistor) |
| R9, R15 | Resistor | 1 kΩ | 2 | Not specified | [Search LCSC](https://www.lcsc.com/search?q=1kOhm%20resistor) |
| R10 | Resistor | 5.1 kΩ | 1 | Not specified | [Search LCSC](https://www.lcsc.com/search?q=5.1kOhm%20resistor) |
| R11, R12 | Resistor | 22 Ω | 2 | Not specified | [Search LCSC](https://www.lcsc.com/search?q=22Ohm%20resistor) |
| R13 | Resistor | 560 Ω | 1 | Not specified | [Search LCSC](https://www.lcsc.com/search?q=560Ohm%20resistor) |
| C1, C2, C3, C4, C5, C10, C11, C12 | Capacitor | 100 nF | 8 | Not specified | [Search LCSC](https://www.lcsc.com/search?q=100nF%20ceramic%20capacitor) |
| C6 | Capacitor | 22 µF | 1 | Not specified | [Search LCSC](https://www.lcsc.com/search?q=22uF%20capacitor) |
| C7, C8 | Capacitor | 10 µF | 2 | Not specified | [Search LCSC](https://www.lcsc.com/search?q=10uF%20capacitor) |
| C9 | Capacitor | 4.7 µF | 1 | Not specified | [Search LCSC](https://www.lcsc.com/search?q=4.7uF%20capacitor) |
| C13 | Capacitor | 100 nF, marked NC/DNP | 1 optional | Not specified | [Search LCSC](https://www.lcsc.com/search?q=100nF%20ceramic%20capacitor) |

### Passive Component Totals

| Value | Quantity placed |
|---|---:|
| 0 Ω resistors | 2 |
| 10 kΩ resistors | 5 |
| 22.1 kΩ resistor | 1 |
| 47.5 kΩ resistor | 1 |
| 1 kΩ resistors | 2 |
| 5.1 kΩ resistor | 1 |
| 22 Ω resistors | 2 |
| 560 Ω resistor | 1 |
| 100 nF capacitors | 8 placed; C13 is optional/DNP |
| 22 µF capacitor | 1 |
| 10 µF capacitors | 2 |
| 4.7 µF capacitor | 1 |

## Recommended Before Assembly

1. Verify the **ESP32 module footprint and pinout** (U2) before PCB fabrication.
2. Check whether U3 and U5 are ordinary LEDs or include the exact series resistor package indicated in the schematic.
3. Confirm C13 should remain unpopulated; the schematic marks it as `NC`.
4. Confirm the package and voltage rating for every unmarked capacitor and resistor.
5. Verify connector pin spacing and mating connectors for J1, J2, J4, J5, and J3.

## Source

The original one-page schematic is included in this repository: [ESP_32_Schematics.pdf](ESP_32_Schematics.pdf).
