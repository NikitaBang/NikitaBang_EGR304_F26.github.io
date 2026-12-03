---
title: Block Diagram
hide:
  - navigation
  - toc
---

# Block Diagram

Nikita Bangiyev, Team 201, Fill-A-Bot

![Main control board block diagram](nikita-block-diagram-final.png){ width="100%" }

Figure 1: Main Control Board block diagram (final design, board Rev 7.1 as built)

Source files: [nikita-block-diagram-final-source.zip](nikita-block-diagram-final-source.zip) (draw.io file and PNG)

## How It Works

The user presses UP for preset 1 or DOWN for preset 2, then presses START. My board sends the preset to Troy's board and tells Clay's board to run the pump. While it fills, my board watches the weight status from Troy and the flow status from Cole. When Troy's board says the target is reached, my board stops the pump. If Cole's board says there's no flow for 3 seconds, it stops the pump and goes to a fault. STOP cancels at any time, and so does taking the cup away.

A photoresistor under the cup spot goes through an op amp and a low-pass filter into the ADC, so the pump only starts when there's a cup. Every button, ribbon signal and state change prints to a laptop over the Nano's USB (PuTTY at 115200 baud). The board also has three status LEDs, but R19-R21 went in as 2.2 ohm instead of 2.2k, so the final code keeps them off (see [Hardware V2.0](../08-Hardware-V2/Hardware-V2.md)).

The boards don't use UART, I2C, or SPI with each other. Each signal between boards is 2 plain wires, so it has 4 states (00, 01, 10, 11), and 00 is always the safe one. The only serial link is the Nano's USB to the laptop, and that's just for status messages.

## Blocks

| Block | What it does | Signal |
|---|---|---|
| Power | 9V adapter, barrel jack, T800mA fuse, and the LD1085V50 5V regulator. The heat sink and the power LEDs (D5, D6) aren't installed. | +5V to every block |
| Microcontroller | PIC18F57Q43 Curiosity Nano. Runs the fill. 5V goes to VTG and VOFF is tied to GND. | |
| Buttons | UP, DOWN, START, STOP with pull-ups and RC debounce | Digital in |
| Cup Sensor | Photoresistor, op amp buffer and gain stage, low-pass filter | Analog in |
| Status LEDs | Dispensing, Done, Fault. On the board, but off in the final code (wrong resistor values) | Digital out |
| Debug | SW5 debug button, and USB serial (UART3) from the Nano to a laptop for status messages. The debug LED isn't installed. | Digital in, serial out |
| Laptop (off-board) | Shows the status messages in PuTTY | USB serial |
| Expansion Headers | J5 (8 spare pins) and 14 test pads on the other spare pins | Digital in / out |
| Ribbon Headers | J1 to Cole, J2 to Clay, J3 to Troy | 2-bit out, 2-bit in |

I left the PIC pin numbers off the diagram to keep it simple. They're on my [Component Selection](../02-Component-Selection/Component-Selection.md) and [Schematics](../04-Schematic/schematic.md) pages.

## Ribbon Connectors

All three headers follow the class standard: 8 wires, pin 8 is ground, and no power pin. Pins 1-2 are my outputs and pins 3-4 come back from the teammate. My inputs have 100k pull-downs (R26-R29), so an unplugged cable reads 00. My outputs go through diodes D7-D10 with 10k pull-downs (R30-R33) after them, so a 0 is 0 V and a 1 is about 4.4 V.

| Pin | J1 (Cole) | J2 (Clay) | J3 (Troy) |
|---|---|---|---|
| 1-2 | Not used | Pump command out | Preset out |
| 3-4 | Flow status in | Not used | Weight status in |
| 5-7 | Not used | Not used | Not used |
| 8 | GND | GND | GND |

| Signal | 00 | 01 | 10 | 11 |
|---|---|---|---|---|
| Pump command (to Clay) | Stop | Run | Not used (stop) | Not used (stop) |
| Preset (to Troy) | Preset 1 | Preset 2 | Preset 3 | Preset 4 |
| Weight status (from Troy) | Not ready | Below target | Target reached | Error |
| Flow status (from Cole) | No flow | Flowing | Not used (no flow) | Sensor fault |

I only use Preset 1 (UP) and Preset 2 (DOWN). The other two codes are still there in case we add more presets. In the final system Troy's board sends 01 while the cup is below the target and 10 when it's reached.

During the system verification, the beep test showed Clay's connector had pins 1 and 2 swapped compared to mine, so my pump command (J2 pin 2) landed on his RC2 instead of RC3. Clay changed his code to read RC2, and after that all four boards worked together.

## How Each Block Meets the Product Requirements

The numbers are from our team [Product Requirements](https://egr304-2026-f-201.github.io/04-Product-Requirements/) page.

| Block | Requirements | How it helps |
|---|---|---|
| Power | 5.1, 5.3, 6.7 | Uses a normal 9V wall adapter and a common 5V regulator (LD1085V50), so the parts are easy to buy. The barrel jack and the T800mA fuse keep the power connection secure and cut it off if something shorts. |
| Microcontroller | 1.2, 2.3, 2.4, 2.6, 4.2, 6.4 | Runs the fill: starts the pump, stops it when Troy's board says the target is reached, and goes back to IDLE for the next cup without a restart. It also stops the pump on a fault, after 3 s with no flow, after 60 s, or when the cup is lifted, so it can't keep dispensing. The preset amounts are in code, so they can change without new hardware. |
| Buttons | 2.1, 3.1, 4.1, 3.5, 6.1 | UP and DOWN pick preset 1 or 2, START starts a fill, and STOP stops the pump at any time. Four buttons is simple enough for a first-time user. |
| Cup Sensor | 1.2, 2.6, 1.3, 6.3 | The pump only starts when a cup is covering the sensor, and it stops if the cup is taken away mid-fill. This keeps water from spraying onto the counter. It works with any cup that blocks the light. |
| Status LEDs and USB serial | 3.2, 3.3, 3.4 | The laptop shows the preset, when it's filling, and when it's done or faulted. The LEDs were supposed to do this without a laptop. That's a fix for [Hardware V2.0](../08-Hardware-V2/Hardware-V2.md). |
| Debug | Testing | SW5 prints a full status line and can force DONE. It isn't tied to one requirement, it's how we tested all the others. |
| Expansion Headers | 4.4 | J5 and the test pads leave 22 spare pins for more presets, a display, or other settings later. |
| Ribbon Headers | 1.1, 2.2, 2.3, 5.3, 5.5 | Bring in Troy's weight status and Cole's flow status, so my board knows how much has been dispensed, and send the pump command to Clay. The box headers are keyed and the ribbons unplug without damage. |

Calibration and zeroing (2.5, 4.3) happen on Troy's scale board, not on mine.

## Parts

| Part | Manufacturer | Part # |
|---|---|---|
| Curiosity Nano (U1) | Microchip | PIC18F57Q43 (DM164150) |
| 5V regulator (U2) | STMicroelectronics | LD1085V50 |
| Regulator heat sink (not installed) | Same Sky | HSE14-384225P |
| 9V wall adapter | Triad Magnetics | WSU090-2000 |
| Barrel jack (J4) | Same Sky | PJ-102AH |
| Fuse (F1) | Littelfuse | 0218.800MXP |
| Photoresistor (LDR1) | Advanced Photonix | PDV-P8103 |
| Op amp (U3) | Microchip | MCP6002-I/P |
| Buttons (SW1-SW5) | Omron | B3F-1000 |
| Ribbon headers (J1-J3) | Wurth Elektronik | 61200821621 |

## Changes

- Final (Dec 3): Added the laptop (PuTTY) block and the USB serial link from the Debug block, since the final code shows all its status there. The hardware is still Rev 7.1. The status LEDs are off in the final code because R19-R21 are the wrong value.
- Rev 7.1 (Nov 25): Updated to match the board as I built it. The power LEDs and the debug LED are surface-mount, and hand-soldering them was too much work without the proper equipment, so they aren't installed. The heat sink isn't installed either, since the current is small.
- Rev 7 (Nov 7): I took the 16x2 LCD off the board, so its block is gone. The status shows on the LEDs now.
- Rev 5 (Nov 4): The LM1086 regulator was backordered, so I switched to the LD1085V50. Same pinout and same 4.9 to 5.1V output.
- After the Oct 26 design review I simplified the diagram: no pin numbers, one block per function, red arrows for power, and black arrows for signals.
- On Oct 22 the team dropped I2C and UART between boards (the professor suggested it) and went with 2-wire signals.

## References

1. Microchip, PIC18F57Q43 Curiosity Nano Hardware User Guide. [Link](https://ww1.microchip.com/downloads/aemDocuments/documents/MCU08/ProductDocuments/UserGuides/PIC18F57Q43-Curiosity-Nano-HW-UserGuide-DS40002186B.pdf)
2. Microchip, PIC18F27/47/57Q43 data sheet. [Link](https://ww1.microchip.com/downloads/aemDocuments/documents/MCU08/ProductDocuments/DataSheets/PIC18F27-47-57Q43-Microcontroller-Data-Sheet-XLP-DS40002147.pdf)
3. STMicroelectronics, LD1085 datasheet. [Link](https://www.st.com/resource/en/datasheet/ld1085.pdf)
4. Same Sky, HSE14-384225P heat sink datasheet. [Link](https://www.sameskydevices.com/product/resource/hse14-384225p.pdf)
5. Triad Magnetics, WSU090-2000 datasheet. [Link](https://catalog.triadmagnetics.com/Asset/WSU090-2000.pdf)
6. Microchip, MCP6002 datasheet. [Link](https://ww1.microchip.com/downloads/en/DeviceDoc/MCP6001-1R-1U-2-4-1-MHz-Low-Power-Op-Amp-DS20001733L.pdf)
7. Advanced Photonix, PDV-P8103 datasheet. [Link](https://media.digikey.com/pdf/data%20sheets/photonic%20detetectors%20inc%20pdfs/pdv-p8103.pdf)
8. Same Sky, PJ-102AH datasheet. [Link](https://www.sameskydevices.com/product/resource/pj-102ah.pdf)
9. Omron, B3F tactile switch. [Link](https://components.omron.com/us-en/products/switches/B3F)
10. Wurth Elektronik, WR-BHD box header. [Link](https://www.we-online.com/en/components/products/WTB_WR_BHD_BOX_HEADER_2_54MM_MALE_PCB)
11. EGR 304 Project Description. [Link](https://embedded-systems-design.bitbucket.io/304/course-info/project-description/)
