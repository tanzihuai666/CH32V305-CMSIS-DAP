# CH32V305 CMSIS-DAP Probe

Open hardware design for a compact USB Type-C debug probe based on the WCH CH32V305FBP6. The intended firmware target is CMSIS-DAP v2 with a virtual COM port and a target SWD interface.

> Status: **Rev A hardware preview**. The schematic, PCB, netlist, copper pours, and native EasyEDA Pro DRC have been checked in software. The board has not been fabricated, assembled, or bench tested.

![PCB top view](docs/images/pcb-top.png)

## Highlights

- 30 x 20 mm, two-layer PCB with chamfered corners
- All 32 components placed on the top side
- USB Type-C input with USBLC6-2SC6 ESD protection
- 12 MHz external crystal
- 3.3 V LDO supply from USB VBUS
- Dedicated 5-pin SWD target interface
- 3-pin 3.3 V UART output
- Status LED and reset/recovery controls
- Optional switched 3.3 V target-power header, disabled by default

The design is a **CMSIS-DAP v2 / CDC UART** probe target. It does not claim full J-Link or ST-Link protocol compatibility.

## Repository Layout

```text
hardware/revA/        EasyEDA Pro folder project
docs/images/          Schematic and PCB previews
docs/DESIGN.md        Circuit blocks, pin map, and layout intent
docs/INTERFACES.md    Connector pinouts and operating limits
docs/BOM.md           Component list with LCSC part numbers
docs/BUILD_AND_TEST.md  Open/export/bring-up checklist
docs/VERIFICATION.md  Software verification evidence and scope
docs/KNOWN_ISSUES.md  Open engineering risks and limitations
verification/         Sanitized netlist and client DRC summary
```

## Board Files

Open the folder project through [`hardware/revA/CH32V305_DAP_RevA.eprj3`](hardware/revA/CH32V305_DAP_RevA.eprj3) in EasyEDA Pro / LCEDA Pro. The companion project uses EasyEDA Pro project version 4.1.128. Keep the entire folder together because the index references the sibling `sch/` and `pcb/` directories.

![PCB bottom view](docs/images/pcb-bottom.png)

![Schematic preview](docs/images/schematic.png)

## Quick Electrical Summary

| Item | Value |
| --- | --- |
| MCU | CH32V305FBP6, TSSOP-20 |
| Host interface | USB Type-C, USB 2.0 High-Speed device target |
| Regulator | AP2112K-3.3, 3.3 V |
| Crystal | 12 MHz, two 33 pF C0G load capacitors |
| Components | 32 placed parts, 26 nets, 113 PCB pads |
| PCB stack | 2 layers, 1.0 mm nominal FR-4 in the editor |
| Target SWD voltage | 3.3 V only; VTREF is an input for target-voltage sensing |
| UART | 3.3 V logic, downloader-side TX/RX labels |
| Optional output | Switched 3.3 V on J4, off by default |

## Verification Snapshot

- Netlist comparison: 32 parts, 26 nets, 104 schematic pins matched to 113 PCB pads.
- EasyEDA Pro client on the sanitized project: 2 copper pours rebuilt and strict DRC `passed=true`.
- Ratsnest after client reload: `0`.
- Local simplified DRC: `0` errors; four D010 warnings come from the official Type-C footprint's slotted shell pads and do not reproduce as client DRC violations.
- No hardware measurements are available yet.

See [`docs/VERIFICATION.md`](docs/VERIFICATION.md) for the test scope and limitations.

## Companion Toolchain

The design was produced with the open plugin repository [LCEDA Official Codex Plugin](https://github.com/tanzihuai666/lceda-official-codex-plugin). That repository documents the desktop CLI integration, AI-authored layout rules, DRC bridge, and third-party skill licenses.

## Safety and Scope

- J2 is for a 3.3 V target. Do not apply a higher target-reference voltage.
- J2 does not power the target. Use J4 only when you intentionally want the probe's limited auxiliary supply.
- Do not connect J4 to an external supply at the same time.
- Software DRC does not prove USB impedance, EMC, thermal performance, connector lifetime, or firmware timing. Review [`docs/KNOWN_ISSUES.md`](docs/KNOWN_ISSUES.md) before fabrication.

## License

The hardware documentation and design files authored for this repository are released under the CERN Open Hardware Licence Version 2 - Strongly Reciprocal (`CERN-OHL-S-2.0`). See [`LICENSE`](LICENSE) and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
