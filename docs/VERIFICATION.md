# Verification Record

## Scope

The checks below validate project structure, connectivity, and software DRC for the Rev A layout. They are not a substitute for fabrication, impedance qualification, EMC testing, or bench bring-up.

## Tool Versions

- EasyEDA Pro / LCEDA Pro desktop CLI: 4.1.128
- Design format: `.eprj3` folder project
- Local plugin integration used during development: `lceda-official` 2.2.11+codex.1
- Upstream engineering skills: `easyeda-eprj3` v2.2.11 and `lceda-layout-skill` v0.6.0 behavior

The published plugin repository also documents its own pinned dependency commits.

## Final Board Result

| Check | Result |
| --- | --- |
| Parts placed on top side | 32 |
| Schematic pins checked | 104 |
| PCB pads checked | 113 |
| Nets in sanitized netlist | 26 |
| Schematic-to-PCB netlist comparison | Match |
| Client copper rebuild | 2 areas rebuilt |
| Client strict DRC | `passed=true` |
| Client ratsnest after reload | 0 |
| Board outline | 30 x 20 mm, two layers |
| Copper lines | 197 |
| Vias | 46 |
| Routed board | Complete, no remaining ratsnest |

Sanitized evidence files:

- [`verification/netlist.json`](../verification/netlist.json): per-part pin/net list and net membership.
- [`verification/client-drc.json`](../verification/client-drc.json): summary of the final client DRC result without session or local path data.

## Local Simplified DRC Notes

The local EasyEDA skill geometry checker reported zero connectivity or clearance errors on the final layout. It emitted warnings on the four slotted mechanical shell pads of the official Type-C footprint because the simplified local checker interprets the slotted copper/drille shape as a conventional annular ring. The native EasyEDA Pro client DRC, which knows the real footprint geometry, passed after copper rebuild.

## Not Yet Verified

- No PCB has been fabricated.
- No board has been assembled or powered.
- No USB High-Speed eye test or 90 Ohm differential impedance measurement was performed.
- No SWD signal-integrity test at the intended 10 MHz clock limit was performed.
- No UART framing, CDC enumeration, or long-duration programming soak test was performed.
- No thermal or power-sequencing measurement was performed.
- No EMC, ESD gun, or connector mechanical lifetime test was performed.

Add measured results, equipment, firmware commit, and scope to a new verification section for each physical board revision.
