# Known Issues and Pre-Fabrication Risks

## High-Priority Before Fabrication

1. **No physical validation:** Rev A has not been fabricated or assembled.
2. **USB impedance:** The USB path is routed as a short top-layer differential pair, but no controlled-impedance stackup or time-domain measurement has been performed.
3. **Type-C footprint review:** The official 16-pin Type-C library footprint should be verified against the purchased connector's drawing and assembly tolerances.
4. **SWD bandwidth:** The intended firmware ceiling is 10 MHz. Actual achievable SWDCLK depends on target wiring, firmware, and signal integrity and has not been measured.

## Functional Boundaries

- The board is designed for CMSIS-DAP v2 plus CDC UART, not native J-Link or ST-Link command protocols.
- J2 supports a 3.3 V target interface. A different target logic voltage requires an explicit divider and level review.
- J2 VTREF is a sense input and does not power a target.
- J4 is an optional small switched supply. Do not back-feed it with another supply.
- The design does not include USB Power Delivery negotiation, USB host mode, JTAG, Trace/SWO, or isolation.

## Layout and Manufacturing Notes

- There are no mounting holes in Rev A.
- Final enclosure, strain relief, and SWD cable-head clearance have not been checked.
- All components are on the top side, but the bottom contains silkscreen labels and local routing.
- Bottom silkscreen legibility and assembly orientation should be confirmed in the final fabrication preview.
- The local simplified geometry checker warns on slotted shell pads of the official Type-C footprint; native client DRC passes. Re-run both checks after any footprint replacement.

## Firmware Integration Items

- Source firmware is not included in this repository.
- Confirm the 12 MHz HSE configuration, USB HS pin mapping, auxiliary-power enable pin, recovery switch polarity, and LED polarity before programming.
- Verify that SWD target reset is driven as open drain or correctly tri-stated when inactive.

## Suggested Rev B Improvements

- Add a controlled-impedance fabricator order and microstrip/coplanar USB stackup calculation.
- Add test points for 3V3, VBUS, SWDCLK, SWDIO, and NRST if board area allows.
- Add connector-edge keepout and enclosure measurements after choosing an actual product housing.
- Consider a USB differential impedance coupon or measurement fixture for pre-production builds.
