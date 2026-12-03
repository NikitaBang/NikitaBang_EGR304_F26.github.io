---
title: Power Budget
---

# Power Budget

This checks that my 9V adapter and 5V regulator can run everything on my board at once, with a 25% safety margin. It only covers my board, since each teammate has their own adapter and regulator. I used the class template (sections A to E).

This is the final version for my board as built (Rev 7.1). The 16x2 LCD and its contrast pot came off in Rev 7, the power LEDs (D5, D6) and the debug LED (D1) aren't installed, and the regulator is the LD1085V50. Rows for parts that came off are left in with a quantity of 0, so you can see what changed from the Rev 5 budget.

## A. Major Components

| Component | Part number | Supply voltage | Qty | Max current (mA) | Total (mA) |
|---|---|---|---|---|---|
| Curiosity Nano (PIC18F57Q43) | DM164150 | 1.8 to 5.5V | 1 | 170.000 | 170.000 |
| Dual op amp | MCP6002-I/P | 1.8 to 6.0V | 1 | 0.856 | 0.856 |
| LCD logic (removed in Rev 7) | NHD-0216K1Z-FL-YBW | 4.5 to 5.5V | 0 | 3.000 | 0.000 |
| LCD backlight (removed in Rev 7) | NHD-0216K1Z-FL-YBW | 4.9 to 5.1V | 0 | 156.000 | 0.000 |
| Cup sensor (LDR + 10k) | PDV-P8103 | 5V | 1 | 0.516 | 0.516 |
| **Subtotal** | | | | | **171.372** |

## B. 5V Rail

| Load | Total (mA) |
|---|---|
| Major components from Section A | 171.372 |
| 2.5V reference divider (two 10k) | 0.258 |
| Ribbon output pull-downs R30-R33 (10k each), all 4 outputs high | 2.064 |
| LCD contrast pot (removed in Rev 7) | 0.000 |
| 3 status LEDs (2.2k each, design value) | 7.026 |
| 5 button pull-ups (10k each, includes the debug button) | 2.576 |
| Debug LED and 5V power LED (not installed) | 0.000 |
| **Total** | **183.296** |
| Safety margin | 25% |
| **Total with margin** | **229.120** |

As built, R19-R21 are 2.2 ohm instead of 2.2k, so the final code keeps the status LEDs off. I left the LED row at the design value, since that's what the board is supposed to draw.

## C. Regulator

| Regulator | Part number | Max current (mA) | Needed (mA) | Remaining (mA) |
|---|---|---|---|---|
| 5V linear regulator | ST LD1085V50 | 3,000 | 229.120 | **2,770.880** |

## D. Power Source

| Power source | Part number | Output | Max current (mA) | Regulator pulls (mA) | Remaining (mA) |
|---|---|---|---|---|---|
| Wall adapter | Triad WSU090-2000 | 9V | 2,000 | 239.120 | **1,760.880** |

The regulator pulls the 229.120mA it supplies, plus up to 10mA of its own quiescent current. The 9V power LED (D6) isn't installed, so it adds 0.

The class template subtracts the regulator's rating from the adapter's rating. That worked with the LM1086 (1,500mA on a 2,000mA adapter), but the LD1085V50 is rated for 3,000mA, so that method goes negative. The adapter is the real limit, so I used the current the regulator actually pulls instead.

## E. Battery Life

N/A. My board runs off a wall adapter.

## How I Used the Power Budget

1. **Picking the adapter and regulator.** In Rev 5 the budget came to 432mA with the margin, mostly from the LCD backlight. That told me I needed at least a 500mA regulator, and I picked a 1.5A part (LM1086) and a 2A adapter to leave room. When the LM1086 got backordered, the budget showed the 3A LD1085V50 would still work, since only the rating went up.
2. **Deciding on the heat sink.** The same budget said the regulator would turn about 2W into heat with the LCD on, which is why the design has a heat sink. Once the LCD came off, I redid the numbers. It's now about 1.1W in the worst case, and the thermal check below passes with no heat sink, so I left it off.
3. **Sizing the fuse.** The worst-case draw from the adapter was 444mA in Rev 5. The T800mA time-lag fuse is almost twice that, so it doesn't blow in normal use or at power-up, but it does on a short.
4. **Checking that the 9V adapter is enough voltage.** The lowest input to the regulator (low adapter voltage, ripple, cord drop) is about 8.4V. The LD1085V50 needs 6.6V to stay in regulation, so there's about 1.8V to spare.

## Thermal Check (no heat sink)

| Item | Value |
|---|---|
| Regulator heat at the budget load: (9.45V - 4.9V) x 229mA + 9.45V x 10mA | 1.14 W |
| Junction to ambient, TO-220 with no heat sink (ST datasheet) | 50 C/W |
| Temperature rise | 56.8 C |
| Junction temperature at a 40 C room | 96.8 C (limit 125 C) |
| Most current it can supply before the limit | 350 mA |

## Conclusions

The adapter and regulator can easily power everything with the 25% margin, and nothing comes out negative. The final board needs about 229mA in the worst case, which is about half of the Rev 5 budget and only about 12% of what the adapter can supply.

The budget uses 170mA for the Nano because Microchip only lists the PIC's max current at 3V, not 5V. The real current is a lot lower than that, which is why the regulator stayed cool during testing even without the heat sink.

The budget also shows the regulator is way bigger than this board needs now. For a [Version 2.0](../08-Hardware-V2/Hardware-V2.md) board, a smaller regulator, or even a 9V 1A adapter, would be plenty.

## Resources

- Final spreadsheet: [Fill-A-Bot-Main-Control-Power-Budget-Final.xlsx](Fill-A-Bot-Main-Control-Power-Budget-Final.xlsx) and a [PDF of it](Fill-A-Bot-Main-Control-Power-Budget-Final.pdf)
- Earlier versions (Rev 5, with the LCD): [Fill-A-Bot-Main-Control-Power-Budget.xlsx](Fill-A-Bot-Main-Control-Power-Budget.xlsx), [Power_Budget_Nikita_Bangiyev.xlsx](Power_Budget_Nikita_Bangiyev.xlsx), and a [PDF of the old page](Power-Budget.pdf)

Datasheets used: [LD1085](https://www.st.com/resource/en/datasheet/ld1085.pdf), [LM1086](https://www.ti.com/lit/ds/symlink/lm1086.pdf), [Triad WSU090-2000](https://catalog.triadmagnetics.com/Asset/WSU090-2000.pdf), [NHD-0216K1Z-FL-YBW LCD](https://newhavendisplay.com/content/specs/NHD-0216K1Z-FL-YBW.pdf), [MCP6002](https://ww1.microchip.com/downloads/en/DeviceDoc/MCP6001-1R-1U-2-4-1-MHz-Low-Power-Op-Amp-DS20001733L.pdf), [PIC18F57Q43](https://ww1.microchip.com/downloads/aemDocuments/documents/MCU08/ProductDocuments/DataSheets/PIC18F27-47-57Q43-Microcontroller-Data-Sheet-XLP-DS40002147.pdf), [PDV-P8103](https://media.digikey.com/pdf/data%20sheets/photonic%20detetectors%20inc%20pdfs/pdv-p8103.pdf).
