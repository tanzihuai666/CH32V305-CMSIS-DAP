# Open, Export, and Bring-Up Checklist

## Open the Project

1. Install a compatible EasyEDA Pro / LCEDA Pro desktop version. The publication check used 4.1.128.
2. Keep the entire `hardware/revA/` folder together.
3. Open `hardware/revA/CH32V305_DAP_RevA.eprj3`.
4. Confirm the PCB outline is 30 x 20 mm and all placed components are on the top side.
5. Rebuild copper pours and run native DRC before making fabrication files.

## Optional Codex Validation

The companion plugin repository is at [tanzihuai666/lceda-official-codex-plugin](https://github.com/tanzihuai666/lceda-official-codex-plugin). Clone it with submodules and configure the desktop CLI path before running its tools.

Use an independent working copy for any CLI-driven DRC or copper rebuild. Do not commit generated session logs.

## Manufacturing Export

Before ordering:

1. Open the PCB in EasyEDA Pro and confirm DRC is clean.
2. Inspect top and bottom copper, solder mask, paste mask, and silkscreen against the rendered previews.
3. Export Gerber, drill files, BOM, and pick-and-place coordinates from the desktop client.
4. Review the Type-C and 1.27 mm header footprints against the exact purchased parts.
5. Confirm layer stack and board thickness with the fabricator. This repository has not completed a controlled-impedance stackup order.

Recommended first fabrication should use a small quantity and a green solder mask if you want the strongest solder-mask bridge margin on fine-pitch parts.

## Initial Bring-Up

1. Inspect the assembled board under magnification for bridges, missing parts, and wrong diode/LED orientation.
2. Check resistance from VBUS, 3V3, and AUX_3V3 to GND before applying power.
3. Power the board from a current-limited USB source with no target connected.
4. Verify the 3.3 V rail and confirm that the probe MCU can be identified and programmed.
5. Check that J4 is off at reset because R8 pulls AUX_EN low.
6. Connect USB to a host and confirm expected device enumeration with the selected firmware.
7. Connect a known 3.3 V target through J2 and test identify, halt, memory read, flash programming, and reset.
8. Measure SWDCLK at several configured speeds. Only report 10 MHz operation after observing it at the target connector.
9. Test J3 UART TX/RX with a 3.3 V loopback or known target.
10. Only after the basics pass, test the optional J4 output and its enable behavior.

## Firmware Baseline Required

This repository does not include firmware source or a prebuilt binary. Before using the board, select and audit a CH32V305 CMSIS-DAP v2 + CDC implementation whose pin map and clock configuration match this schematic. In particular, confirm:

- External crystal selection is 12 MHz.
- PB6/PB7 are configured for the CH32V305 USB HS device interface.
- PA13/PA14 are used for target SWD.
- PC7 hold/recovery and PA5 auxiliary enable behavior match the firmware.
- PA8 LED polarity is active low.
