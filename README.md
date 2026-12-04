# GET THE FLOCK OUT

A 16-bit-style stealth game. Sneak through a night-time city, stay out of the surveillance cameras' view, and take every camera down before the police close in.

**▶ Play it here: https://laustenfaund.github.io/get-the-flock-out/**

Runs in any modern desktop browser (a Chromebook works). It needs a **keyboard and mouse**, so it won't work on phones yet. Sound is on: press **M** to turn the music on or off.

## Controls

| Key | Action |
|---|---|
| **W A S D** / arrow keys | Move |
| **E** (hold) | Disable a camera you're standing next to (Hands, Multi-tool, Bolt Cutters) |
| **Mouse click** | Fire a ranged tool (Slingshot, Egg Chicken, Ray Gun) |
| **1–9** | Equip a tool |
| **B** | Open or close the backpack · **Esc** closes it |
| **Q** | Cloak (once you've earned it) |
| **M** | Music on/off |

## How it plays

- **Cameras** shine a fixed cone of light. Step into one and it logs you, and that camera is **locked** (padlock) until your logs clear. Three logs start a **manhunt**.
- **One or two logs** clear on their own if you stay out of every camera's view for 15 seconds.
- **Police** arrive by squad car and chase you if they can see you. Break line of sight for 10 seconds and a donut rolls down the top street. Once it passes the middle, the officers follow it away and your logs clear. Each new camera that logs you during a manhunt sends another squad car.
- **Cars** drive in their lanes. Don't get hit.
- You get **2 seconds of safety** each time you appear in a block.
- Disable every camera to clear the block. The map then scrolls to the next section of the city, and each block gets busier.
- There are **42 blocks**. Clear the last one to get the flock out.
- Each block's music is in its own mode: Blocks 1–7 run Ionian through Locrian in D, then the key rises a half step and the cycle repeats, ending in G.
- **Don't shoot the police.** Hitting an officer brings every unit in the city. If they catch you, you lose everything and start over.

## Tools

You start with your Hands. Each new tool, weapon or skill unlocks once you've taken down half of a block's cameras.

| Block | Unlock | How it works |
|---|---|---|
| Start | Hands | Hold E for 3s |
| 1 | Multi-tool | Hold E for 1.5s |
| 2 | Bolt Cutters | Instant |
| 3 | Slingshot | Click to fire. Range ½ block, 3 hits per camera, unlimited ammo |
| 4 | Egg Chicken | Click to fire. Range ¾ block, 2 hits per camera, rests 7.5s after 3 eggs |
| 5 | Ray Gun | Click to fire. Range 1 block, 1 hit per camera, recharges 7.5s per shot |
| 6 | Cloak | Press Q. 10s invisible to cameras, police and cars, Hands only while it's on |

Ranged shots need a clear line: buildings block them.

## About

Designed by laustenfaund and built with Claude. Rules, numbers and design decisions are in [DESIGN.md](DESIGN.md). Everything (graphics, music and sound) is generated in the browser from one HTML file, with no image or audio files.
