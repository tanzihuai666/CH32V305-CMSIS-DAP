# Connector and Control Interfaces

## J1 - USB Type-C

- Function: USB device connection to a host computer.
- Role: USB sink/device only.
- Protection: USBLC6-2SC6 on data and VBUS.
- CC configuration: CC1 and CC2 each have a 5.1 kOhm pulldown.

## J2 - Target SWD

| Pin | Net | Direction / limit |
| --- | --- | --- |
| 1 | VTREF | Input only; target reference voltage, 3.3 V design target |
| 2 | SWDIO | Bidirectional through 22 Ohm R5 |
| 3 | SWCLK | Probe output through 22 Ohm R6 |
| 4 | NRST | Target reset; intended open-drain behavior |
| 5 | GND | Signal ground |

Important:

- J2 does not supply target power.
- The VTREF sense divider is intended for a 3.3 V target. Check component ratings and divider range before using another reference voltage.
- Keep the SWD cable short during initial bring-up.

## J3 - Downloader-Side UART

| Pin | Net | Direction |
| --- | --- | --- |
| 1 | UART_TX | Probe transmit, 3.3 V logic |
| 2 | UART_RX | Probe receive, 3.3 V logic |
| 3 | GND | Ground |

TX/RX are labeled from the probe's point of view. Cross them to the target's RX/TX when wiring a target.

## J4 - Optional Switched 3.3 V Output

| Pin | Net | Direction / limit |
| --- | --- | --- |
| 1 | AUX_3V3 | Switched 3.3 V output |
| 2 | GND | Ground |

Important:

- Disabled by default by the 10 kOhm pulldown R8 on `AUX_EN`.
- Do not parallel J4 with an external bench supply.
- Verify firmware control of U1 pin 5 before relying on this output.

## SW1 and SW2

- SW1: pulls `HOLD_N` to GND. Intended for recovery/IAP or hold behavior according to firmware.
- SW2: resets the probe MCU through `RESET_N`.

## D2 Status LED

D2 is connected between the 3.3 V rail and U1 pin 12 through R7. It is intended to illuminate when pin 12 sinks current.
