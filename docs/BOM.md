# Bill of Materials

The design uses 32 components from the LCEDA / LCSC official library. LCSC part numbers are listed for reproducibility; verify stock, lifecycle status, and footprint against the supplier before ordering.

| Ref | Value / Part | Category | Package / supplier footprint | LCSC |
| --- | --- | --- | --- | --- |
| J1 | TYPE-C16PIN | USB Type-C receptacle | USB-C-SMD_TYPE-C16PIN | C393939 |
| D1 | USBLC6-2SC6 | USB ESD protection | SOT-23-6 | C7519 |
| U1 | CH32V305FBP6 | USB HS / debug MCU | TSSOP-20 | C5123443 |
| U2 | AP2112K-3.3TRG1 | 3.3 V LDO | SOT-23-5 | C51118 |
| U3 | TPS22919DCKR | Switched load supply | SC-70-6 | C2149796 |
| X1 | X322512MSB4SI | 12 MHz crystal | 4-pad 3.2 x 2.5 mm | C9002 |
| J2 | CSEC102-0502A001C1AC | Target SWD connector | 1.27 mm 1x5 SMD | C5632707 |
| J3 | PM1.27-1x3PLT-H4.3-R | UART connector | 1.27 mm 1x3 SMD | C55218861 |
| J4 | PZ1.27-1x2PLT-L7.2-R | Auxiliary power header | 1.27 mm 1x2 SMD | C55213900 |
| SW1 | TS-1088R-02026 | Recovery / hold switch | 3.9 x 3.0 mm SMD | C455280 |
| SW2 | TS-1088R-02026 | MCU reset switch | 3.9 x 3.0 mm SMD | C455280 |
| D2 | KT-0603R | Red status LED | LED 0603 | C2286 |
| C1, C2 | CL10C330JB8NNNC | 33 pF C0G crystal load | C0603 | C1663 |
| C3, C6, C7, C8 | CC0603KRX7R9BB104 | 100 nF decoupling | C0603 | C14663 |
| C4, C5 | CL10A475KO8NNNC | 4.7 uF bulk capacitor | C0603 | C19666 |
| R1, R2 | RMC06035.1K1%N | 5.1 kOhm CC pulldown | R0603 | C269716 |
| R3, R4, R8, R9, R10 | 0603WAF1002T5E | 10 kOhm | R0603 | C25804 |
| R5, R6 | RMCF0603FT22R0 | 22 Ohm SWD series resistor | R0603 | C2479410 |
| R7 | 0603WAF1001T5E | 1 kOhm LED resistor | R0603 | C21190 |
| R11, R12 | 0603WAF2200T5E | 220 Ohm UART series resistor | R0603 | C22962 |

## Notes

- Capacitors C1 and C2 should remain C0G/NP0 for temperature stability.
- Do not substitute a different crystal load value without recalculating load capacitance and checking the firmware clock definition.
- The official Type-C footprint should be reviewed against the actual connector drawing before the first fabrication order.
- The BOM does not include an enclosure, cable, programming fixture, or test points unless added in a later revision.
