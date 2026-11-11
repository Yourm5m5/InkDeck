# InkDeck Enclosure: Assembly Guide

![Exploded view](images/inkdeck-exploded.png)

The numbers below match the labels in the exploded view. The outer size is **153 × 82.6 × 23.5 mm**.

## Parts

| # | Part | Type | Qty | Notes |
|---|---|---|---|---|
| 1 | Button caps | Printed | 3 | Plungers that press the tact switches; flange stops them falling out |
| 2 | Front shell | Printed | 1 | Screen window, button holes, LilyGo ribs, PCB standoffs, screw bosses |
| 3 | LilyGo T5 4.7" E-Paper S3 | Bought | 1 | ESP32-S3 + 960 × 540 e-paper + microSD |
| 4 | 6 × 6 mm tact switches | Bought | 3 | PREV / NEXT / MENU, soldered on the grip PCB |
| 5 | InkDeck grip PCB | Made (JLCPCB) | 1 | Buttons, PCM12 power switch, motor driver, connectors |
| 6 | M2 × 5 screws | Bought | 4 | Grip PCB → front-shell standoffs |
| 7 | LiPo battery, 605060 (~60 × 50 × 6 mm) | Bought | 1 | Sits in the battery pocket in the back cover |
| 8 | 10 mm coin vibration motor | Bought | 1 | Clicks into the snap cradle in the back cover |
| 9 | Back cover | Printed | 1 | Clamp posts, battery pocket, motor cradle, grip ridge |
| 10 | M2 × 10 screws | Bought | 6 | Back cover → front-shell bosses |
| 11 | Foam pads, 5 mm round × 1 mm | Bought (cut from foam tape) | 4 | Between the clamp posts and the LilyGo |
| — | M2 heat-set inserts | Bought | 10 | 4 in the PCB standoffs, 6 in the case bosses |
| — | JST-SH 6-pin cable | Bought | 1 | Grip PCB J3 → LilyGo GPIOs |
| — | JST-PH 2-pin cables | Bought | 2 | Battery → J1, J2 → LilyGo battery socket |

## How every component is mounted

| Component | Held by | How it stops moving |
|---|---|---|
| **LilyGo T5** | Front shell + back cover | 4 corner ribs and a divider rib stop it sliding sideways. The screen rests on the front plate, and 4 **clamp posts** in the back cover press it down through 1 mm foam pads when the case is closed. |
| **Grip PCB** | Front shell | 4 **standoffs** with M2 heat-set inserts, at the exact hole positions from the KiCad file (3.5 mm from each edge). 4 × M2 × 5 screws. The standoff height puts the tact switches right behind the button caps. |
| **Coin motor** | Back cover | **Snap cradle**: a ring the size of the motor with 3 small lips that click over its edge, plus a slot for the wires. Its adhesive backing sticks it to the back plate too. |
| **Battery** | Back cover | Full-height **battery pocket** (1.6 mm walls) with a notch for the wires. Foam tape on the back plate stops it rattling. |
| **Power switch** | Grip PCB | Soldered to the PCB. The lever pokes through a slot into a recessed finger pocket in the top edge, so it can't get switched on in a bag. |
| **Case** | 6 × M2 × 10 | Bosses sit in strips above and below the electronics, so no screw passes through a component. |
| **Cables** | Front shell | The J3 cable runs through a notch in the divider rib; the battery wires leave the pocket through its notch. |

![Back cover mounts](images/inkdeck-back-inside.png)
![Front shell mounts](images/inkdeck-front-inside.png)
![Electronics fitted](images/inkdeck-front-fitted.png)

## Assembly steps

**Before you start:** press the **10 M2 heat-set inserts** into the 4 grip-PCB standoffs and the 6 case bosses of the front shell, using a soldering iron at about 220 °C (PLA) or 245 °C (PETG).

1. **Button caps.** Lay the front shell face-down and drop the **3 caps (1)** into the button holes from the inside, flange down.
2. **Display.** Lay the **LilyGo (3)** screen-down between the corner ribs, with its USB-C facing the left-edge opening.
3. **Grip PCB.** Place the **grip PCB (5)** switch-side-down on the 4 standoffs so the **switches (4)** sit on the caps and the power-switch lever goes into its slot. Fix it with **4 × M2 × 5 (6)**.
4. **Wire up.**
   - **J3 → LilyGo:** run the 6-pin cable through the notch in the divider rib to IO10, IO39, IO45, IO48, 3V3 and GND (pin table in `firmware/FIRMWARE.md`).
   - **J2 → LilyGo battery socket:** 2-pin JST-PH cable. **Check that red goes to +** before plugging in.
5. **Motor.** Solder the motor wires straight to the **M1 pads** (don't fit a pin header there; it would hit the front plate). Click the **motor (8)** into the snap cradle in the back cover, wires out through the slot.
6. **Battery.** Put foam tape in the battery pocket, press the **battery (7)** in and plug it into **J1**.
7. **Foam pads.** Stick the **4 foam pads (11)** onto the ends of the clamp posts.
8. **Close.** Fit the **back cover (9)** and fix it with **6 × M2 × 10 (10)**. The posts now clamp the LilyGo.
9. **Test.** Slide the power switch on and press MENU. The motor should buzz and the library should appear.

## Why components sit where they do

| Component | Location | Reason |
|---|---|---|
| Grip PCB + buttons | Right side, under your thumb | One-handed page turning |
| Battery | Behind the screen | Keeps the case narrow; the biggest flat area |
| Motor | Behind the grip | You feel the buzz right where your hand is |
| Power switch | Top edge, recessed | Easy to reach, hard to bump by accident |
| USB-C | Left edge | Away from the hand holding the grip |
| Case screws | Strips above/below the electronics | In v2 the corner bosses overlapped the LilyGo and grip-PCB corners |

## Files

| File | What |
|---|---|
| `step/` and `stl/inkdeck_front_shell / back_cover / button_cap` | Printable parts (print 3 caps) |
| `step/inkdeck_assembled_assembly.step` | Coloured assembly **with all the electronics**, each part named (opens in Fusion 360) |
| `step/inkdeck_exploded_assembly.step` | The same, exploded |
| `step/inkdeck_assembly.step` / `stl/inkdeck_assembly.stl` | Printed parts only, assembled |
| `images/` | Exploded view, mounting views, renders, dimensioned drawing |

> Placeholders until the real parts arrive: screen window position, USB-C, microSD, battery size, clamp-post positions (they should land on flat board, not components) and the power-switch lever length. Grip-PCB holes, switch, connector and motor-pad positions are taken from `PCB/Inkdeck.kicad_pcb`.
