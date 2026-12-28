# Manufacturing

- Four layers, 1.6 mm, 100 × 60 mm
- All assembled parts are on the top side
- Part numbers are LCSC numbers, see [bom.csv](bom.csv)

## Before ordering

1. Open the board in KiCad and fill the copper zones (**B**). They may be unfilled in the saved file.
2. Run DRC. The known warnings concern silkscreen appearance, library differences of BOOT1 and RESET1, and unused pins of J1.
3. Regenerate the Gerber files, bill of materials and placement file. They are not kept in this repository.
4. Check part availability, especially U6, U8, D17 and D18.

## Assembly

- **Do not populate:** C46, R2, R11, R15 and R62. Without R62 and C46, U8 works as a fixed 3.3 V version.
- **Solder by hand:** J5 (2×4 pin header, 2.54 mm), J7 (1×3 pin header, 2.54 mm) and J6 (TE 1355505-1). The mating parts for J6 are listed in [hardware.md](hardware.md).
- **BOOT1 and RESET1** can be left out. The ESP32-C6 can usually be programmed over USB without them.
- **D17 and D18** are the surge suppressors for the CAN lines. Install them before using the board in a vehicle. C233494 (SZNUP2105LT1G) and C719799 (SZNUP2105LT3G) are the same part on different reel sizes, so either can be used.

## Cost estimate

Based on BOM and JLCPCB assembly, price is in the range of 70-80 euro each including VAT.

## 3D model

[board.step](board.step) was created with KiCad (`kicad-cli pcb export step`). It does not include J1, J5, J6, J7, BOOT1, RESET1, U6, U8 and U10, so measure the connectors separately before designing an enclosure.
