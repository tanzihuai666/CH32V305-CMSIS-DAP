# Design Notes

## Architecture

| Block | Principal parts | Purpose |
| --- | --- | --- |
| USB Type-C input | J1, D1, R1, R2 | USB data, VBUS, CC1/CC2 5.1 kOhm pulldowns, ESD protection |
| 3.3 V supply | U2, C3, C4, C5 | AP2112K-3.3 regulation and local decoupling |
| Clock | X1, C1, C2 | 12 MHz crystal with C0G load capacitors |
| MCU | U1 | CH32V305FBP6 USB HS device and debug-probe controller |
| SWD interface | J2, R5, R6 | Target VTREF sense, SWDIO, SWCLK, NRST, GND |
| Reset and recovery | SW1, SW2, R3, R4, C6 | Hold/recovery input, reset, pullups, and filtering |
| UART | J3, R11, R12 | Downloader-side 3.3 V TX/RX and GND |
| Status | D2, R7 | PA8 active-low indicator |
| Optional target power | U3, R8, C7, J4 | Switched 3.3 V output, disabled at reset |

## Power Tree and Grounding

- J1 supplies `VBUS`; D1 protects USB data and VBUS.
- U2 converts VBUS to the `3V3` rail.
- C5 is the LDO input bulk capacitor, C4 is the output bulk capacitor, and C3 decouples U1 pin 14 near the MCU.
- The board uses a continuous top and bottom GND pour with stitching vias. Local ground returns are supplemented by via connections near decoupling and protection parts.
- The design uses a single GND domain. There is no deliberate split plane.

## Main MCU Mapping

| U1 pin | Net | Function in this design |
| --- | --- | --- |
| 1 | RESET_N | MCU reset with switch and RC filtering |
| 2 | V_SNS | Target VTREF sense divider node |
| 3 | TX3 | UART TX before 220 Ohm series resistor R11 |
| 4 | RX3 | UART RX before 220 Ohm series resistor R12 |
| 5 | AUX_EN | Enables optional target supply U3 |
| 6-9 | Unconnected | Reserved on this Rev A design |
| 10 | HOLD_N | Recovery / IAP control with pullup and SW1 |
| 11 | NRST | Target reset output to J2 |
| 12 | LED_N | Active-low status LED sink |
| 13 | DIO | MCU SWDIO before 22 Ohm series resistor R5 |
| 14 | 3V3 | MCU supply and decoupling point |
| 15 | CLK | MCU SWCLK before 22 Ohm series resistor R6 |
| 16 | USB_DM | CH32V305 USB HS D- pin |
| 17 | USB_DP | CH32V305 USB HS D+ pin |
| 18 | GND | MCU ground |
| 19 | XI | Crystal input |
| 20 | XO | Crystal output |

Pin names must be checked against the CH32V305 datasheet during any Rev B change. MCU pin multiplexing and alternate-function naming can differ between package variants.

## USB Path

- J1's reversible D+/D- contacts are merged into one differential pair on the top layer.
- The path runs from Type-C through D1 (USBLC6-2SC6) and then to U1 pins 16 and 17.
- The differential pair is routed on the top layer without layer changes. The USB protection part is placed between the connector and MCU.
- The board is a two-layer design. A controlled 90 Ohm differential stackup and impedance coupon have not been qualified; this remains a pre-fabrication review item.

## Clock

- X1 is a 12 MHz crystal.
- C1 and C2 are 33 pF C0G capacitors, selected to approximate a 20 pF crystal load with PCB and pin stray capacitance.
- The crystal and capacitors sit near U1 pins 19 and 20. Other high-activity signals are routed around the clock area.
- The intended reference firmware defines `HSE_VALUE` as 12 MHz. Verify the matching firmware clock tree before first power-up.

## USB Type-C Configuration

- R1 and R2 provide 5.1 kOhm pulldowns on CC1 and CC2 so the board presents itself as a USB sink/device.
- This is a device-only port. The schematic does not implement a USB source role, Power Delivery negotiation, or SuperSpeed lanes.
- J1 is a 16-pin Type-C receptacle selected from the LCSC official library.

## SWD, Reset, and Recovery

- J2 pins are `VTREF`, `SWDIO`, `SWCLK`, `NRST`, and `GND`.
- R5 and R6 are 22 Ohm series resistors in the SWDIO and SWCLK paths.
- `VTREF` is divided by equal 10 kOhm resistors R9 and R10; C8 filters the divider output before U1's sense input.
- `NRST` is an open-drain-style target reset path in the intended firmware. No push-pull high drive is implied by the schematic.
- SW1 pulls `HOLD_N` low. Its firmware recovery/IAP behavior depends on the CH32V305 boot and application configuration.
- SW2 resets the probe MCU.

## UART

- J3 is the downloader-side UART header: pin 1 TX, pin 2 RX, pin 3 GND.
- R11 and R12 are 220 Ohm series resistors for basic pin protection.
- Logic level is 3.3 V. Do not connect RS-232 voltage levels or a 5 V-driven UART directly.

## Optional Target Supply

- U3 is a TPS22919 load switch.
- R8 pulls `AUX_EN` low so J4 is off while U1 is in reset or high impedance.
- C7 provides output decoupling.
- J4 pin 1 is switched 3.3 V and pin 2 is GND.
- This output is intended for small auxiliary loads, not as a general-purpose laboratory supply.

## PCB Layout Intent

- Board outline: 30 x 20 mm rectangle with 1 mm corner chamfers.
- Mounting: no dedicated mounting holes; the outline is intended for compact inline cable-probe use.
- Assembly: every placed part is on the top side.
- Layer use: top layer carries most signals and local interconnects; bottom layer is primarily GND pour with short cross-under routes and stitching.
- Silkscreen: connector functions and pin names are placed on the bottom where top-side space is congested; confirm legibility in the fabrication preview before ordering.
- The design avoids board-edge components except the intentional overhang/edge proximity required by board-edge connectors and headers. Review assembly clearance for the final enclosure.
