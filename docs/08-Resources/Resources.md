---
title: Resources
---

## Overview

This page holds the code I used to test my actuation and motor control board. The board reads direction commands from teammates' boards and drives the FAN8100N H-bridge, which lights one of two LEDs to show forward or reverse motion.

The full team software, including the code for the IR distance-sensing and IMU boards, is on our team website: [Team 208 Software](https://asu-egr304-2026-f-208.github.io/07-Software/).

## How the Code Works

Each teammate's board sends two plain digital lines instead of serial data: a **CW** line and a **CCW** line.

| CW line | CCW line | Meaning | Output |
| --- | --- | --- | --- |
| HIGH | LOW | Object close (higher value) | Forward LED on |
| LOW | HIGH | Object far (lower value) | Reverse LED on |
| LOW | LOW | Middle / no command | Both off (stop) |
| HIGH | HIGH | Invalid | Both off (stop) |

The main loop reads both connectors and decides one command:
* If only one teammate's board is sending a command, the board follows it.
* If both boards agree, it follows them.
* If they disagree, it stops, so it never drives in a direction that conflicts with a sensor.

When it switches direction, `setMotor()` always turns the opposite H-bridge input off first. This keeps the FAN8100N from briefly entering its both-high brake state.

### Pin Assignments

| Pin | MCC Name | Direction | Connected To |
| --- | --- | --- | --- |
| RA1 | C1_CW | Input | Connector 1, pin 1 (Caden, CW) |
| RB2 | C1_CCW | Input | Connector 1, pin 2 (Caden, CCW) |
| RD0 | C2_CW | Input | Connector 2, pin 1 (Joseph, CW) |
| RD1 | C2_CCW | Input | Connector 2, pin 2 (Joseph, CCW) |
| RA2 | FWD | Output | FAN8100N FORWARDA |
| RA0 | REV | Output | FAN8100N REVERSEA |

## LED Test Code (main.c)

This is the code used to test my board's LED output with my teammates' boards.

```c
/*
 * SBWB Actuation Board - "motor" (LED) driven by teammates' boards
 * Emma Cumiford - EGR304 Team 208
 *
 * Target : PIC18F57Q43 Curiosity Nano, MPLAB X + XC8 + MCC Melody
 *
 * HOW THE TEAM SIGNALS WORK (matches Caden's code):
 *   Each teammate sends TWO plain digital lines, not serial data.
 *     CW  line HIGH, CCW line LOW  -> higher value (object close)  -> FORWARD
 *     CW  line LOW,  CCW line HIGH -> lower value  (object far)    -> REVERSE
 *     both LOW                     -> middle / nothing             -> STOP
 *
 * MY PINS (from my website / block diagram):
 *   Connector 1  pin 1 = RA1  -> MCC custom name C1_CW
 *   Connector 1  pin 2 = RB2  -> MCC custom name C1_CCW
 *   Connector 2  pin 1 = RD0  -> MCC custom name C2_CW
 *   Connector 2  pin 2 = RD1  -> MCC custom name C2_CCW
 *   Pin 8 on both connectors = GND (tie to teammate GND!)
 *
 *   RA2 -> FAN8100N FORWARDA  -> MCC custom name FWD (output)
 *   RA0 -> FAN8100N REVERSEA  -> MCC custom name REV (output)
 *
 * WIRING TO CADEN'S BOARD (his code):
 *   Caden J7 pin 2 (RA5, CLOCKWISE)        -> my Connector 1 pin 1 (RA1)
 *   Caden J7 pin 3 (RB3, COUNTERCLOCKWISE) -> my Connector 1 pin 2 (RB2)
 *   Caden GND (J7 pin 8 or J2 pin 2)       -> my Connector 1 pin 8
 *
 * Joseph's board goes on Connector 2