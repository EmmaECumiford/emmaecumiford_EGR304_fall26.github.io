---
title: Component Selection
---

## Overview

The motor control board only needs two main components: a **motor driver (H-bridge)** and an **actuator**. The microcontroller sends forward/reverse logic signals to the H-bridge. The H-bridge switches power from the supply to the actuator and controls which direction it moves. Apart from these two parts, the board only needs basic support components such as decoupling capacitors, a power input, and connectors.

Because the two parts have to work together electrically, choosing one limits the options for the other. We chose the **FAN8100N** dual H-bridge first because our professor recommended it, it accepts 3.3 V and 5 V logic directly from the microcontroller, and its through-hole DIP package is easy to put on a PCB. However, the FAN8100N is a low-voltage driver. Its motor supply is rated for 1.8–9 V, and each channel can supply up to 1.5 A peak.

These limits ruled out most of the actuators we looked at. Typical linear actuators, including the two VEVOR models we compared, run on 12 V, and Option 1 draws up to 5 A. Both are above the FAN8100N's ratings. The **mini push-pull solenoid** was the only option that fit. It runs on 5–12 V, draws only 0.58 A at 9 V (the manufacturer's recommended "best balance" setting), and connects with two wires. Its tradeoffs are a short 5 mm stroke, a low 40 g pull force, and on-times kept to about 1 second.

### Final Design Update

The final board replaces the solenoid with an **LED system**: two LEDs wired in opposite directions across the FAN8100N's outputs. When the H-bridge drives forward, one LED lights. When it drives in reverse, the other lights. This shows the bidirectional function the work bench needs (raising and lowering) without the solenoid's short on-time and heat limits. The rest of the drive circuit is the same one the solenoid would use, so a real actuator can be connected later without redesigning the board.

The load supply was also lowered from 9 V to **6 V**. That is within the FAN8100N's 1.8–9 V range and is plenty for the LEDs. Each LED has a series current-limiting resistor, sized as:

R = (V_supply − V_drop,H-bridge − V_f,LED) / I_LED

Using [V_f] V for the LED and a target of [I_LED] mA gives [R] Ω.

The LEDs draw only tens of milliamps, far below the FAN8100N's 1.5 A per-channel limit, so the driver runs cool with a large safety margin.

### Actuation

| Option | Pros | Cons |
| --- | --- | --- |
| ![](acuator.png)<br>Option 1.<br>VEVOR 12V Linear Actuator, 18 in stroke (OK648-1500N)<br>$42.90/each<br>[link to product](https://www.vevor.com/linear-actuators-c_11633/vevor-linear-actuator-12v-18-inch-high-load-330lbs-1500n-linear-actuator-0-19-s-linear-motion-actuator-with-mounting-bracket-and-ip54-protection-p_010211529221) | \* High load capacity (330 lbs / 1500 N)<br>\* Current draw is documented (5 A)<br>\* Mounting brackets included<br>\* IP54 dust and splash protection | \* Requires 12 V, above the FAN8100N's 9 V limit<br>\* Draws up to 5 A, above the FAN8100N's 1.5 A rating<br>\* No built-in position feedback<br>\* Only a 25% duty cycle<br>\* Slow (0.19 in/s) and physically large |
| ![](Act2.png)<br>Option 2.<br>VEVOR 12V High-Speed Linear Actuator, 20 in stroke (OK648-1000N)<br>$43.90/each<br>[link to product](https://www.vevor.com/linear-actuators-c_11633/vevor-linear-actuator-12v-20inch-0-55-s-high-speed-220lbs-1000n-ip54-protection-p_010779702477) | \* Fast travel speed (0.55 in/s)<br>\* Quiet (≤50 dB)<br>\* Built-in limit switches stop the motor at the ends of travel<br>\* IP54 dust and splash protection | \* Requires 12 V, above the FAN8100N's 9 V limit<br>\* Current draw not listed, so H-bridge sizing is uncertain<br>\* Lower load capacity than Option 1 (220 lbs / 1000 N)<br>\* No built-in position feedback<br>\* Long (24.6 in retracted body) |
| ![](act3.png)<br>Option 3.<br>Mini DC Push-Pull Solenoid, 5 mm (0.2 in) stroke (DS-0420S)<br>$15.96/each<br>[link to product](https://a.co/d/00NUZCQU) | \* Runs on 5–12 V DC, within the FAN8100N's supply range<br>\* Low current draw (0.40 A at 6 V, 0.58 A at 9 V, 0.77 A at 12 V)<br>\* Small and light (12 x 11 x 38.2 mm, 13.5 g)<br>\* Simple 2-wire connection (90 mm cable) | \* Very short stroke (5 mm)<br>\* Low pull force (40 g max)<br>\* Short-term use only: max ~1 s continuous on-time to avoid overheating<br>\* Runs hotter at higher voltages |
| ![](led.png)<br>Option 4.<br>[LED part number, color] x2<br>$[price]/each<br>[link to product]([LED link]) | \* Very low current draw (tens of mA)<br>\* Shows forward and reverse drive clearly (one LED per direction)<br>\* No on-time or overheating limits<br>\* Cheap,