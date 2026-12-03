---
title: Hardware V2.0
---

# Hardware V2.0

My Rev 7.1 board worked in the final system test. With all four boards connected, it read Cole's flow status and Troy's weight status, ran Clay's pump, and stopped it at the target. Building and testing it still showed a lot of things I'd do differently. This page goes through what I'd change in a Version 2.0 board and why, using my schematic.

![Main Control Board schematic, Rev 7.1](../04-Schematic/Nikita-Main-Control-Schematic.png){ width="100%" }

Figure 1: Rev 7.1 schematic (the full-size PDF is on my [Schematics](../04-Schematic/schematic.md) page)

## 1. Status LEDs that can't hurt the PIC

![Status LEDs section of the schematic](v2-status-leds.png){ width="35%" }

Figure 2: Status LEDs. R19-R21 should be 2.2k.

The three status LEDs (D2-D4) are supposed to show Dispensing, Done, and Fault. When I built the board, R19-R21 went in as 2.2 ohm instead of 2.2k. That lets way too much current through the LEDs and into RD0-RD2. The green and red LEDs stopped working, and later the board started restarting every time the yellow LED turned on. The final code keeps the LEDs off and shows the status on a laptop instead, which means you need a laptop to see what the machine is doing. That's not good for requirements 3.3 and 3.4 (feedback while filling, and showing when it's done).

For V2.0 I would:

- Print the resistor value next to every resistor on the silkscreen, and meter each resistor before soldering it in. 2.2 ohm and 2.2k only differ by one color band.
- Drive the LEDs through a small transistor, so the PIC pin only supplies a few mA no matter what resistor is there. A mistake like this would then cost an LED instead of a pin.
- Put a small display back on the board. I took the LCD off in Rev 7 to keep things simple, but requirement 3.2 says the user should see the amount they picked, and two presets with no display is hard to use.

## 2. Indicator LEDs I can actually solder

![Power section of the schematic](v2-power.png){ width="80%" }

Figure 3: Power input. D5 and D6 (power LEDs) are crossed out because they were never installed.

The power LEDs (D5, D6) and the debug LED (D1) are 0805 surface-mount parts. Hand-soldering them was too much work without the proper equipment, so they were never installed. That came back to bite me: during the system test MPLAB said "low target voltage" and nothing on the board showed whether it had power. I had to meter TP2, TP3, and TP4 one at a time to find where the 5V stopped.

For V2.0 the power and debug LEDs would be through-hole, like the status LEDs, so there's always a light that says the board has 9V and 5V.

## 3. Test points you can clip onto

The test points (TP2-TP5, TP9, and the rest) are bare round pads. You can touch them with a probe, but you can't clip onto them, so measuring 5V while pressing buttons meant holding a wire on TP4 by hand. For V2.0 I'd use through-hole wire loops for VIN, +5V, GND, and CUP_ADC, with labels, and put an extra ground loop next to the ribbon headers.

## 4. Better ribbon outputs

![Ribbon interface section of the schematic](v2-ribbons.png){ width="100%" }

Figure 4: Ribbon interfaces. D7-D10 and R30-R33 are on my outputs, R26-R29 on my inputs.

My outputs go through diodes D7-D10 with 10k pull-downs (R30-R33) after them. The design called for 1N5817 Schottky diodes, but I built it with 1N4007s, which drop about 0.6V. A high on the ribbon ended up around 4.4V, which is only a little over the 4.0V a 5V PIC input needs in its default (Schmitt-trigger) mode. The boards reading my outputs needed their input pins set to TTL levels to read it reliably.

For V2.0 I'd use the Schottky diodes like the design says (they only drop a few tenths of a volt), or replace each diode with a series resistor. A resistor gives a full 5V high and still limits the current if a teammate's pin is set up wrong. I'd keep the pull-downs on both sides.

## 5. Pin labels on every ribbon header

During the system verification, Clay's pump wouldn't run. The beep test showed that his connector had pins 1 and 2 swapped compared to mine, so my pump command landed on the wrong pin of his PIC. It took a while to find, because nothing on either board says which wire is which.

For V2.0 I'd print the pin numbers and signal names right next to J1-J3 (for example "1 C1, 2 C0, 3 S1, 4 S0, 8 GND"). The whole team would also use one shared header symbol and footprint from a team library, so pin 1 is in the same place on every board.

## 6. A smaller, safer power section

The final [Power Budget](../05-Power-Budget/Power-Budget.md) is about 229mA in the worst case, with the margin. The LD1085V50 is rated for 3A and the adapter for 2A, so both are a lot bigger than this board needs now that the LCD is gone. For V2.0 I'd use a smaller regulator that still doesn't need a heat sink, and drop the heat sink footprint (HS1) to save space.

The power input (Figure 3) also has no reverse-polarity protection. J4 goes straight through F1 to the regulator, so an adapter with the wrong polarity would put -9V on C3 and U2. I'd add a diode or a P-channel MOSFET right after the fuse.

![J5 expansion header](v2-expansion.png){ width="50%" }

Figure 5: J5. Pin 1 is +5V and pin 2 is ground, right next to each other.

J5 puts +5V on pin 1 right next to ground on pin 2. We used J5 pin 1 for the fake-Troy test wire, and one slip onto pin 2 would short the 5V rail. For V2.0 I'd move +5V away from ground on J5, or feed it through a small resettable fuse.

## 7. A cup sensor that ignores room light

![Cup sensor section of the schematic](v2-cup-sensor.png){ width="100%" }

Figure 6: Cup sensor (LDR, buffer, gain stage, and filter)

The cup sensor is an LDR in a divider (LDR1, R5), then a buffer and a gain stage (U3A, U3B), then a filter (R10, C9). It worked, but the reading depends on the room light and on how the cup sits. In testing, the reading jumped between about 600 and 3000 while the cup was moved around, and the 2148/1948 thresholds had to be picked for the room we tested in. For V2.0 I'd put a small shroud around the LDR, or switch to a reflective IR sensor that has its own LED, so the room light doesn't matter.

## Summary

| # | Change | Why |
|---|---|---|
| 1 | Resistor values on the silkscreen, transistor LED drivers, a small display | Wrong LED resistors burned out LEDs and reset the PIC. Status should show without a laptop. |
| 2 | Through-hole power and debug LEDs | The 0805 LEDs were never installed, so there was no power light when we needed it. |
| 3 | Wire-loop test points | You can't clip onto bare pads. |
| 4 | Schottky diodes or series resistors on the ribbon outputs | A 4.4V high is too close to the input threshold. |
| 5 | Pin labels and one shared header footprint for the team | Clay's pins 1 and 2 were swapped compared to mine. |
| 6 | Smaller regulator, reverse-polarity protection, safer J5 | The board only needs about 229mA, and a wrong adapter or a slipped wire shouldn't break anything. |
| 7 | Shrouded LDR or a reflective IR sensor | The reading changes with room light. |
