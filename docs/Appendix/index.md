---
title: Appendix
---

# Appendix

## Ribbon Wiring for All Four Boards

Each signal between boards is 2 plain wires (4 states), and 00 is the safe default. The ribbon is straight through, so pin 1 on my header is pin 1 on the teammate's header. This is what each board has to wire to match mine.

| Ribbon pin | Cole (flow, J1) | Clay (pump, J2) | Troy (weight, J3) |
|---|---|---|---|
| 1 | Not used | Pump command C1 in (from my RD4) | Preset C1 in (from my RF6) |
| 2 | Not used | Pump command C0 in (from my RD3) | Preset C0 in (from my RF5) |
| 3 | Flow status S1 out (to my RC7) | Not used | Weight status S1 out (to my RE1) |
| 4 | Flow status S0 out (to my RC6) | Not used | Weight status S0 out (to my RE0) |
| 5-7 | Not used | Not used | Not used |
| 8 | GND | GND | GND |

All boards use 5V logic. Every input should have a pull-down so an unplugged cable reads 00, and every output starts low at power-up. There's no power pin on the ribbon. My outputs go through a diode with a 10k pull-down after it (R30-R33). With the 1N4007s I used, a high on my side shows up as about 4.4V, so the boards reading it should set their inputs to TTL levels.

In the final system test, Clay's connector turned out to have pins 1 and 2 swapped compared to mine, so my pump command (pin 2) landed on his RC2. Clay changed his code to read RC2. A beep test from pin to pin before powering up is the fastest way to catch this.

## Main Board States

This was the plan for my firmware, based on Cole's flow chart. The final fill program on my [Resources](../09-Resources/Resources.md) page follows it.

| State | Pump command | Preset | Waiting for | Goes to |
|---|---|---|---|---|
| Idle | 00 (stop) | Preset 1 or 2 | UP picks preset 1, DOWN picks preset 2. START with a cup in place and weight status 01 | Filling |
| Filling | 01 (run) | Locked | Weight status 10 | Done |
| | | | No flow for 3 seconds, or flow status 11 | Error |
| | | | STOP, or the cup is removed | Cancel |
| Error | 00 (stop) | Preset | Fault LED flashes until STOP | Idle |
| Done | 00 (stop) | Preset | Done LED stays on for 3 seconds | Idle |
| Cancel | 00 (stop) | Preset | LEDs off for 1 second | Idle |

In the final code the LEDs are off (R19-R21 are the wrong value), so every state change prints to the laptop instead. The timing stayed the same: 3 s with no flow, 3 s in Done, 1 s in Cancel, plus a 60 s limit on any fill. SW5 prints a status line, or forces Done while filling.

STOP cancels from any state, and a weight status of 11 (error) also goes to Error. A ribbon input only counts once it reads the same 3 times in a row (10 ms apart), so a read in the middle of a change gets ignored. The container weight is hard-coded on Troy's board for the demo.

## Revision History

| Rev | Date | Changes |
|---|---|---|
| 1 | Oct 19, 2026 | First schematic (UART ribbon) |
| 2 | Oct 25, 2026 | Footprints, 9V power LED (R25, D6), LCD notes |
| 3 | Oct 25, 2026 | 2-wire ribbon signals, 100k pull-downs, jumpers and test points on the ribbon signals, part numbers on every part |
| 4 | Oct 30, 2026 | Cleanup after the design review, simpler block diagram |
| 5 | Nov 4, 2026 | Regulator changed to the LD1085V50, new ribbon connector symbol, new C4 part number |
| 6 | Nov 6, 2026 | Footprints moved into my NB library, Nano socket and heat sink footprints added |
| 7 | Nov 7, 2026 | LCD, J6, J9, and the ribbon jumpers removed. Diodes and pull-downs added on the ribbon outputs. J5 changed to 2x5 and spare pins sent to test pads |
| 7 (PCB) | Nov 9, 2026 | PCB finished: trace fixes, bigger NB, 3D models, silkscreen cleanup, 5 mil solder mask clearance |
| 7.1 | Nov 25, 2026 | As built: D7-D10 are 1N4007. D1, D5, D6 (surface-mount indicator LEDs) and the HS1 heat sink marked not installed. Hardware test code added |
| Final | Dec 3, 2026 | Final fill program used with all four boards. Final BOM and power budget, block diagram shows the USB serial link to the laptop, new Hardware V2.0 and Resources pages. No hardware changes from 7.1. |
