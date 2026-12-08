---
title: Bill of Materials
tags:
- bill of materials
- actuation
---

## Overview
This Bill of Materials documents Project SBWB's (Self-Balancing Work Bench) actuation and motor control board. It lists every part needed for one prototype unit, along with its manufacturer, supplier, and datasheet. The board takes 9 VDC from a wall adapter through a barrel jack, regulates it down to 5 V for the logic, and uses an on-board FAN8100N H-bridge motor driver IC to drive its output under control of the microcontroller. In the final design, the output is two LEDs wired in opposite directions, which show the board's forward and reverse drive in place of the originally planned actuator. A power LED, a debug LED, and a debug pushbutton are included for indication and manual input. This page documents the parts that make up the subsystem, so it can be referred to and replicated.

Some important notes: Unit Quantity is how many of each component are in one module. Unit Prototype Cost is the cost of one of that component, and Total Prototype Cost is what it costs to buy enough of that part for one complete prototype. Parts listed as $0.00 come from the PRLTA 109 lab stock. # Ordered counts extra parts bought for breadboarding and replacements, not the number the board needs. The Date Ordered, # Received, and Surplus columns track orders as they come in.

## Final Design Changes
Compared with the original BOM, the final board:
* Adds two output LEDs and their current-limiting resistors, which replace the actuator as the board's output
* Uses a 9 V, 2.2 A wall supply (179-SWI18-9-N-P5-ND)

Parts that were purchased but not used in the final build, such as the DS-0420S solenoid actuator, are still listed in the BOM so the order history stays accurate. Their Unit Quantity is set to 0, they are counted as surplus, and they are not included in the prototype cost.

## Bill of Materials

![Bill of Materials for the motor control board](EmmaC_EGR304_BOM.png){ width="100%" }

**Figure 1:** Emma's Bill of Materials

## Resources

* [BOM (PDF)](EMMAC_EGR304_BOM_PDF.pdf)
* [BOM (Excel)](EMMAC_EGR304_BOM.xlsx)