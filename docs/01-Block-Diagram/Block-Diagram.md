---
title: Individual Block Diagram
tags:
- block diagram
- actuation
---

## Overview
This block diagram shows how my individual subsystem, the actuation control board, fits into the team's Self-Balancing Work Bench. It shows how power, control signals, and team connections flow between the microcontroller, the H-bridge motor driver, and the output stage.

In the final design, the linear actuator was replaced with an **LED system** made of two LEDs. Each LED lights for one drive direction, so the board can show its bidirectional (extend/retract) function without the mechanical actuator. The H-bridge drive circuit is the same one that would run the actuator.

## Block Diagram

![Individual block diagram for the actuation control subsystem](block2.png)

## Block Descriptions

* **Microcontroller:** A PIC18F57Q43 Curiosity Nano controls the subsystem. It generates a PWM signal on pin RA2 to drive the H-bridge, and uses six digital I/O pins (RA1, RB2, RB3, RD0, RD1, RD2) to communicate with the rest of the team.
* **Motor driver:** A FAN8100N H-bridge receives the 3.3 V PWM signal from the microcontroller on IN1. It switches 6 V DC to the output stage, so the low-power microcontroller can control a higher-power load and reverse its polarity.
* **LED system (output):** Two LEDs are wired in opposite directions across the H-bridge outputs. One LED lights when the bridge drives forward and the other lights in reverse. This stands in for the actuator and shows both directions of motion.
* **Power levels:**
  * **6 V DC:** load supply switched by the H-bridge to the LED system
  * **3.3 V:** all logic-level signals between the microcontroller, the H-bridge, and the team connectors
* **Sensor:** This subsystem has no sensor of its own. It acts on commands and data sent from teammates' boards (IR distance sensing and IMU) through the team connectors.
* **Team connections:** Two 8-pin team connectors link this board to the rest of the system. On each connector, pins 1–3 carry 3.3 V digital signals to the microcontroller (RA1/RB2/RB3 on the first, RD0/RD1/RD2 on the second), and pin 8 is a shared ground.

## How Each Block Meets the Team Product Requirements

* **PIC18F57Q43 Curiosity Nano:** Every team member uses the same microcontroller, so code and pin conventions stay consistent across boards. Its hardware PWM module gives adjustable drive strength, which the leveling function needs to make smooth corrections instead of all-or-nothing motion.
* **FAN8100N H-bridge:** The work bench has to raise and lower each side, so the actuator must move in both directions. The H-bridge reverses the load polarity. It also isolates the 3.3 V logic from the higher-voltage load, which protects the microcontroller.
* **LED system:** It shows that the board can command both directions of motion, which is the core actuation requirement. The LEDs make that easy to see and test safely without a high-current actuator attached.
* **Team connectors:** Using the team's shared 8-pin standard means any board can plug into any other. The digital lines carry the tilt and distance data the actuation board needs to decide when and which way to move.
* **Shared ground and 3.3 V logic:** A common ground and common logic level keep the signals between boards reliable. This meets the requirement that the subsystems work together as one system.

## Source Files

* [Block diagram source files (.zip)](block_diagram_source.zip)

