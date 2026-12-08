---
title: Schematic
---

## Overview

This schematic shows the actuation and motor control board for Project SBWB (Self-Balancing Work Bench). The board's job is to drive a load in both directions when the microcontroller tells it to. In the final design, that load is an **LED system**: two LEDs that show forward and reverse drive in place of the actuator.

Power comes in at 12 V DC through a barrel jack, passes through a fuse, and is regulated down to 5 V by an LM7805 to power the logic. The Curiosity Nano microcontroller sends forward and reverse signals to a FAN8100N H-bridge motor driver. The H-bridge's outputs are brought out through the test-pin header to the LED system. Three headers carry the microcontroller's I/O pins off the board so other subsystems, such as the distance-sensing and IMU boards, can connect. A power indicator LED, two test points, a test-pin header, a debug LED, and a debug push button make the board easier to test and troubleshoot. This schematic documents how the subsystem is wired, so it can be referred to, built, and replicated.

![Schematic of the motor control board](Schematic4.png){ width="900" }

**Figure 1:** Emma's motor control board schematic

## Schematic Description

The board takes 12 V DC in, regulates it to 5 V for the logic, and uses a FAN8100N H-bridge driver to drive the output in either direction under control of the microcontroller. It is split into the following blocks.

**Microcontroller:** The Curiosity Nano (PIC18F57Q43, EGR304 board) is the main controller. Its 5 V and ground pins connect to the board's supply rails, and C4 (0.1 µF) decouples its supply. Its I/O pins are labeled with net names that go to the connectors, the motor driver, and the debug circuits.

**Connectors (J4, J5, J6):** Three 702460801 headers bring the microcontroller's I/O pins off the board so the other subsystems can connect.
* **J4** carries RA1, RB2, and RB3 on pins 1–3, with ground on pin 8.
* **J5** carries RD0, RD1, and RD2 on pins 1–3, with ground on pin 8.
* **J6** is an extra header that brings out spare pins (RA7, RA6, RA5, RB1, RC4, RC5, RC6) for added signals or future expansion.

**Power Supply:** 12 V comes in through the barrel jack (J1). F1 (2.5 A) protects the board from overcurrent. An LM7805 linear regulator steps 12 V down to 5 V for the logic. C1 (0.33 µF) on its input and C2 (0.1 µF) on its output keep it stable. D1, with current-limiting resistor R1 (330 Ω), is a power indicator LED that lights when 5 V is present. Test points TP1 (12 V input after the fuse) and TP2 (5 V regulator output) allow quick voltage checks with a multimeter.

**Motor Driver:** The FAN8100N H-bridge drives the output. Its logic supply (VCC) runs from 5 V, and its motor supplies (PVCCA, PVCCB) come from the motor supply rail. C3 (0.1 µF) decouples the supply. The microcontroller controls direction through FORWARDA (RA2) and REVERSEA (RA0). Driving FORWARDA high lights one LED, driving REVERSEA high reverses the polarity and lights the other, and driving both brakes the output. Channel A's outputs (OUT1A, OUT2A) carry the drive signals. Channel B is unused.

**LED System and Test Pins Connector (J7):** A fourth 702460801 header collects the board's key signals in one place.
* **Pins 1–2** carry TP1 (12 V input) and TP2 (5 V regulator output) for supply checks.
* **Pins 3–4** carry the H-bridge outputs (LEDout1 and LEDout2) to the LED system. The two LEDs are wired in opposite directions across these pins, each with its own current-limiting resistor, so one LED lights for each drive direction.

This lets the supply voltages and the driver outputs be checked with a multimeter or oscilloscope without probing the components directly. The remaining pins are not connected.

**Motor Connector (J3):** J3 is a 2-pin connector footprint for the DS-0420S solenoid that was originally selected. It is left unconnected in the final design, since the LED system replaced the solenoid. It stays on the board so a real actuator can be added in a future version.

**Debugging LED:** D2, with current-limiting resistor R2 (330 Ω), is driven by the LED DEBUG pin (RC2) on the microcontroller. It lets the code show status visually during testing.

**Debugging Push Button:** SW1 connects the BUTTON DEBUG pin (RC3) to ground when pressed. R3 (10 kΩ) pulls the pin up to 5 V, so the pin reads high normally and low when the button is pressed. This gives a manual input for testing the code.

**Design Note:** Unless stated otherwise, every resistor is rated for 1/4 W, every capacitor is rated for 50 V, and the fuse is rated for 2.5 A.

## Resources

* [Schematic (PDF)](schematic.pdf)
* [KiCad project (.zip)](yippiept2.zip)