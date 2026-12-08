---
title: Hardware V2.0
---

## Overview

The Version 1.0 board worked: it regulated power, read team data through the connectors, and used the FAN8100N H-bridge to show forward and reverse drive with two LEDs. Building and testing it showed several places where the design could be stronger. The improvements below are what I would change in a Version 2.0, using the schematic below for reference.

![Version 1.0 schematic](Schematic4.png)

## Improvements

### 1. Make the motor supply match the driver's rating

In the V1.0 schematic, the FAN8100N's motor supply pins (PVCCA and PVCCB) are labeled +12V. The FAN8100N's operating range is only 1.8–9 V, with a 10.5 V absolute maximum. The board was run from a 9 V wall supply, so it worked, but the schematic labels don't match the real design, and someone plugging in a 12 V adapter could damage the driver. In V2.0, the supply nets would be labeled with their real voltage, and the board would have a dedicated motor rail sized for whichever driver and actuator are chosen. I would also add reverse-polarity protection (a series diode or P-channel MOSFET) at the barrel jack, since J1 currently has none.

### 2. Replace the linear regulator with a buck converter

The LM7805 drops 9 V to 5 V by turning the difference into heat. At the power budget's worst-case current of about 0.54 A, that is roughly 2.2 W, which is too much for a TO-220 package without a heatsink. A small switching buck converter would provide the same 5 V rail with much higher efficiency and much less heat. At minimum, V2.0 should leave room on the board for a heatsink on the regulator.

### 3. Use a driver that can run a real actuator

The FAN8100N's 9 V and 1.5 A limits are the reason the linear actuators were ruled out and the LEDs were used instead. A self-balancing work bench needs real motion, so V2.0 should use a driver rated for a 12 V actuator. A driver such as the TI DRV8871 (6.5–45 V, 3.6 A peak) would handle small 12 V actuators. A higher-current driver such as the VNH5019 (up to 24 V, 12 A continuous) could run the VEVOR actuator from Option 1, which draws up to 5 A. Both are still controlled with forward/reverse or PWM inputs, so the microcontroller code would barely change.

### 4. Add current sensing and position feedback

The V1.0 board has no way of knowing what the load is doing. It only sends commands. In V2.0, I would add a current-sense output from the driver (the VNH5019 has one built in) to an analog pin on the Curiosity Nano. That lets the code detect a stalled or overloaded actuator and shut it off. I would also add a connector for limit switches or a position potentiometer, so the board can tell how far each leg has moved instead of relying only on timing.

### 5. Clean up the output connections

In V1.0, the motor connector J3 is left unconnected. The output LEDs are wired off the board through the test-pin header J7. The H-bridge outputs are also labeled MotorOut1/MotorOut2, while J7 uses LEDout1/LEDout2. In KiCad, different labels create separate nets, so these names have to match for the connection to exist. In V2.0, the H-bridge outputs would go to one dedicated output connector with consistent net names. For a demonstration build, the two LEDs and their resistors would be placed on the board itself.

### 6. Use the second H-bridge channel and add bulk capacitance

Channel B of the FAN8100N is unused in V1.0. Since a work bench has more than one leg, V2.0 could use the second channel (or a second driver) to control two actuators from one board. A motor driver running a real actuator also needs a larger bulk capacitor on the motor supply, close to the driver, to absorb current spikes when the motor starts and reverses. V1.0 only has a 0.1 µF capacitor there.

### 7. Smaller fixes

* Use the spare pins on J6 for the feedback signals from improvement 4, instead of leaving them as general extras.
* Size the fuse for the final actuator's current instead of the V1.0 load.
* General time managment and better system for coding the microcontrollers. 

## Summary

Version 1.0 proved that the control logic, team communication, and bidirectional drive all work. Version 2.0 would focus on running a real actuator safely: a driver and supply rated for 12 V, a more efficient 5 V rail, feedback so the board knows what the actuator is doing, and cleaner, correctly labeled output connections.