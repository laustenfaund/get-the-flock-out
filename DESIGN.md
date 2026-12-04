# GET THE FLOCK OUT: design notes

The working reference for building the game: every rule and number that's been settled, why, and where it lives in the code. Player-facing instructions are in [README.md](README.md).

- **Play:** https://laustenfaund.github.io/get-the-flock-out/
- **Code:** everything is in `index.html` (one file, no assets). Graphics are drawn with canvas, and music and sound are synthesized with Web Audio.
- **Sound test page:** a separate Claude artifact ("Flock Sound Test") that plays each block's theme and chase music in every mode and key. Its music builder mirrors `buildTheme` in the game. If you change the music, change both.

---

## 1. Structure of a run

| Rule | Value |
|---|---|
| Blocks in a run | **42** (`TOTAL_BLOCKS`) |
| After Block 42 | Finale screen "YOU GOT THE FLOCK OUT", finale jingle, **Play again** returns to Block 1 |
| Clearing a block | Disable every camera |
| Block layout | Generated from a seed per block (`generateLevel(depth)`), so a block is always the same city |
| Map position | Blocks sit on an outward spiral (`spiralAt`): Block 1 is (0,0), shown in the HUD |

**Block size grows busier, then levels off.**

| | Formula | Caps at |
|---|---|---|
| Vertical roads | `min(4, 2 + floor(depth/2))` | 4 by Block 5 |
| Horizontal roads | `min(3, 2 + floor(depth/3))` | 3 by Block 4 |
| Cameras | `min(candidates, 6 + depth)` | 47 on Block 42 (48 possible spots) |
| Police in a normal manhunt's first wave | `min(5, 2 + floor(depth/3))` | 5 by Block 10 |

*depth = block number − 1.*

**Block transition** (`win` → `stepTransition`): the player teleports out (0.6s), the old and new blocks scroll in the spiral's direction (1.2s), and the player teleports in at the bottom middle (0.6s). The "Block _ clear!" message is hidden when the next block loads.

---

## 2. Player

| Rule | Value |
|---|---|
| Move speed | 150 units/s |
| Spawn point | Bottom middle of the block, on the lowest horizontal street |
| Spawn grace | **2s** after appearing: cameras can't log you, cars can't hit you, the sprite blinks (`GRACE_TIME`) |
| Run over by a car | Retry the block (permadeath during a swarm) |

---

## 3. Cameras and logs

| Rule | Value |
|---|---|
| Cone | Fixed light cone, blocked by buildings. The pole's base is a blind spot |
| Log | Stepping into a cone logs you once per camera. Double beep, red cone |
| **Logged camera is locked** | Can't be disabled by hand or shot until your logs clear. Shows a red padlock and "LOGGED: LOCKED UNTIL LOGS CLEAR" |
| Logs to start a manhunt | **3** (`EXPOSURE_THRESHOLD`) |
| 1–2 logs cool off | Stay out of every active camera's view for **15s** (`LOG_COOL_TIME`). The HUD counts down ("flagged 12s"), and being seen resets it. When it clears: "Logs Cleared" + chime, padlocks removed |
| Cloak during the cool-off | Counts as out of view |

*Why the cool-off exists:* without it, 1–2 logs could never clear (only a manhunt's end cleared logs), and a block could become impossible to finish if the logged cameras were the last ones left.

---

## 4. Tools, weapons and skills

**One unlock per block**, granted once **half that block's cameras** are disabled (`UNLOCKS`, `checkUnlock`). The backpack lists items in the order they're acquired. To add future items, append to `UNLOCKS` (and `TOOL_DEFS` for tools).

| Block | Unlock | Type | How it works |
|---|---|---|---|
| Start | Hands | Hold E | 3.0s |
| 1 | Multi-tool | Hold E | 1.5s (twice as fast as Hands) |
| 2 | Bolt Cutters | Hold E | Instant |
| 3 | Slingshot | Click to fire | Range ½ block, 3 hits per camera, fires as fast as you click, unlimited |
| 4 | Egg Chicken | Click to fire | Range ¾ block, 2 hits per camera, rests **7.5s** after every 3 eggs |
| 5 | Ray Gun | Click to fire | Range 1 block, 1 hit per camera, recharges **7.5s** after each shot |
| 6 | Cloak | Q | 10s invisible to cameras, police and cars, then 20s cooldown |

- **Unlock animation** (1.8s, `checkUnlock`/`stepUnlock`): the world pauses, the screen dims, the player holds the item overhead with light rays and a jingle. Tools are equipped automatically.
- **The Cloak is not switched on automatically** when acquired. It shows "Press Q to cloak".
- **While cloaked:** Hands are the only tool, and you can't switch. When the cloak ends, the previously equipped item comes back (`cloak.prev`).
- **Hold-E range:** within 46 units of the pole.
- **Ranged shots** need a clear line, so buildings stop them. A miss is wasted. One "block" of range = the distance between road centre lines, averaged across both axes (`blockSize`), so range shrinks in later, tighter blocks.
- **Hits accumulate per camera** as damage (`cam.dmg += 1/hits`), so tools can be mixed. A red bar shows partial damage.
- **No tool is "loud":** firing never triggers a log.

---

## 5. Police

**Manhunt** (`startManhunt`), triggered by the 3rd log:
- The first wave arrives by **squad car**: cars drive in from the nearest edge to the cameras farthest from you, staggered 0.5s apart, and each drops one officer.
- Each **additional log during the manhunt** sends another squad car to that camera (`dispatchCar`). There's no cap on officers.
- Officers see you up to 150 units away if no building is in the way, move at 118 units/s, and catch you within 18 units. They walk through buildings.
- Squad cars drive at 230 units/s, stop 30 units short of the camera, wait 1.2s, then drive off. They can't hit you.

**Ending a manhunt: the donut** (`sendDonut`, `updateDonut`, `endManhunt`):
1. Police go **10s** without seeing you (`MANHUNT_FORGET_TIME`).
2. A pink frosted donut with sprinkles (twice a character's height) **rolls like a wheel** in from the right along the **top horizontal street**, from right to left, at 170 units/s, with a little tune.
3. Until it passes the **middle of that street**, police keep hunting and can still catch you.
4. When it passes the middle, all officers stop chasing and **follow it off the left side of the screen**, cars still arriving turn around, your logs clear, and **"Logs Cleared"** appears.

**Shooting an officer: the swarm** (`startSwarm`):
- 20 officers appear around the edges, with 4 more every 1.5s up to 34. They always know where you are, move at 165 units/s, and the cloak doesn't hide you.
- The swarm never stands down, and the block can't be cleared during it.
- Caught (or run over) during a swarm = **BUSTED: permadeath**. You lose all tools and the cloak and restart at Block 1.

**Caught in a normal manhunt:** retry the same block. Unlocks already earned are kept.

---

## 6. Cars

- One car per road, at 80–130 units/s, looping off the edges.
- Cars drive in the **right-hand lane for their direction of travel**, 18 units from the centre line. Screen y points down, so eastbound cars keep south, westbound north, southbound west, and northbound east.

---

## 7. Music

Everything is synthesized live (`scheduleMusic`, a 25ms look-ahead scheduler). **M** mutes music only. The setting is saved in the browser as `flockMusic`.

**Each block has its own mode and key** (`blockMusic`, `buildTheme`):

| Blocks | Key | Mode order |
|---|---|---|
| 1–7 | D | Ionian, Dorian, Phrygian, Lydian, Mixolydian, Aeolian, Locrian |
| 8–14 | E♭ | same |
| 15–21 | E | same |
| 22–28 | F | same |
| 29–35 | F♯ | same |
| 36–42 | G | same (Block 42 = G Locrian) |

After each Locrian block the key rises a half step and the cycle restarts on Ionian.

**Sneaking theme** (92 bpm, swung):
- Four bars: I – IV – II – V of the block's mode. The **home chord is a plain triad**; the other three are 7th chords.
- Walking bass with a half-step approach into the next chord, sub-bass, brushed drums, a pad and vibraphone.
- The melody is written in scale degrees (`LEAD_DEG`), so it's built from the mode's own notes and hits each mode's characteristic note.
- **Tension rises with each log:** 1 log adds vibraphone stabs and brings the lead forward; 2 logs add a kick pulse, faster hi-hats, a high string drone, and move the lead up an octave.

**Chase music** (150 bpm, 168 in the swarm):
- Also written in scale degrees (`CHASE_DEG`, `CHASE_PAD`, `ARP_DEG`), so it follows the block's mode and key.
- **Gets tenser with each officer:** the bass filter opens a little with every officer. 6+ officers add chord stabs, 10+ add an arpeggio, and 16+ or the swarm add a siren-like wail and the faster tempo.

**Mix:** a compressor on the master output, a filtered echo on the lead, vibes and stabs, and stereo spread. Music level 0.95, sound effects 2.2.

**Audio pausing:** browsers can pause audio (sleep, headphones, tab switches). `wakeAudio` resumes it on the next key, click, focus or when the tab is visible again.

**Jingles and effects** (`SFX`): block clear, caught, run over, busted, new item, finale, logs cleared, donut, locked camera, plus a sound for each tool (pry, whir, snip, twang, cluck-pop, zap, cloak shimmer, recharge pings).

---

## 8. Graphics

- The game runs in 960×640 world units and is drawn at **half resolution (480×320)**, scaled up with hard pixel edges, plus a scanline overlay.
- Pixel sprites are defined as text grids (`sprite`): the player (green hoodie), officers, cars in six colours, squad cars with flashing light bars, camera poles, item icons, and the donut (drawn per frame so it rolls, `paintDonut`).
- The city is painted once per block (`buildMap`): textured roads, crosswalks, lane lines, 3/4-view buildings with lit windows, rooftop clutter, and a hedge border.
- Camera cones, lights and glows use dithered patterns, the 16-bit way to fake transparency.

---

## 9. Code map (`index.html`)

| Area | Functions |
|---|---|
| Level generation | `generateLevel`, `carveBlock`, `makeCone`, `spiralAt` |
| Run and block flow | `resetGame`, `loadLevel`, `win`, `stepTransition`, `finale` |
| Main loop | `update` (game rules), `draw` (rendering), `loop` |
| Tools | `TOOL_DEFS`, `UNLOCKS`, `checkUnlock`, `stepUnlock`, `fire`, `updateProjectiles`, `disableCamera` |
| Cloak | `tryActivateCloak`, cloak handling in `update` |
| Logs | camera loop in `update`, `clearLogs` |
| Police | `startManhunt`, `dispatchCar`, `updatePoliceCars`, `sendDonut`, `updateDonut`, `endManhunt`, `startSwarm`, `caught`, `busted` |
| Music | `MODES`, `buildTheme`, `scheduleMusic`, `sneakStep`, `chaseStep`, `chaseLevel` |
| Sound effects | `SFX`, `play`, `tone`, `noise` |
| Graphics | `buildMap`, `sprite`, `charFrames`, `drawChar`, `paintDonut`, `dither` |
| HUD and menus | `updateHud`, `renderBackpack`, `toast` |

---

## 10. Open items and known rough edges

- **Needs a full real playthrough on a Chromebook.** Every feature has been tested on its own in a headless browser, but not a whole run on real hardware. Late blocks (40+ officers, many audio voices) are the likeliest place for slowdown.
- Police walk through buildings (by design so far).
- Squad cars can't hit the player.
- Keyboard and mouse only: no phone controls yet.
- Future tools, weapons and skills go after the Cloak in `UNLOCKS` (Block 7 onward).

---

## 11. Where the game lives

- **GitHub repo:** `laustenfaund/get-the-flock-out`. GitHub Pages serves `index.html` from the `main` branch.
- **Claude artifact:** "GET THE FLOCK OUT", kept in sync with the repo.
- **Sound test:** Claude artifact "Flock Sound Test".
- Older copies (`index (2/3/4/7).html`) in Google Drive › Downloads are the pre-16-bit version and are out of date.
