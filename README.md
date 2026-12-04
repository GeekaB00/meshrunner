# MESH RUNNER 2.0

**A Commodore 64 platformer about carrying a packet across a LoRa mesh network.**
Play as Geekaboo, hop from repeater to repeater, hack the firewalls and take down
**the Evil Spammer** before his spam buries the Mesh for good.

![The boss fight: the Evil Spammer spits fans of message bubbles](docs/screenshots/boss-fight.gif)

An SDC Crew production, 2026 · Original idea: **Geekaboo**

---

## Play it

| File | What it is |
|---|---|
| [`bin/mesh-runner-2.d64`](bin/mesh-runner-2.d64) | Disk image. Real C64 with a 1541 or an Ultimate 64: `LOAD"*",8,1` then `RUN` |
| [`bin/meshrunner-2.prg`](bin/meshrunner-2.prg) | Single program file. Drag it onto [VICE](https://vice-emu.sourceforge.io/) (`x64sc`) |

PAL machine, joystick in **port 2**.

| Control | In the game |
|---|---|
| LEFT / RIGHT | run |
| UP | jump |
| FIRE | shoot (every shot costs a little signal) |
| DOWN | hack a live firewall right in front of you |

On the title screen: **FIRE** starts, **LEFT/RIGHT** turns the music on or off, **UP** opens the
Mesh security check (NIGHTMARE MESH, once it is unlocked).

## The game

| | |
|---|---|
| ![Title screen](docs/screenshots/title.png) | ![The Spammer gloats on every GET READY screen](docs/screenshots/get-ready-taunt.png) |
| ![Sector 2: Static Field](docs/screenshots/gameplay.png) | ![Hacking a firewall](docs/screenshots/firewall-hack.png) |

- **Seven sectors** of the Mesh, each ending at a gateway. Your signal drains all the time:
  link every repeater tower to refill it, and stay out of static zones and away from jammers.
- **Launch pads, packet lifts and two routes** through most sectors.
- **Firewall hacking:** stand next to a live firewall, press DOWN and copy the arrows before
  the TRACE bar fills up. Crack it and it goes dark for good (+300). Get TRACED and it stays
  locked, and the Spammer sends a drone after you.
- **The Evil Spammer** taunts you before every sector, and in his lair he fights back with
  fans of message bubbles. Pop them or dodge them.
- **Seven secrets**, three hidden rooms (a radio amateur's shack, a C64 tribute and a
  hacker's den), golden floppies, power-ups and a hi-score table.
- **NIGHTMARE MESH**: find all seven secrets in one game, then crack the security check on
  the title screen with the code wheel from the manual.

![The Evil Spammer](docs/screenshots/boss-bubbles.png)

<details>
<summary><b>Spoilers: the secret sector</b></summary>

Hack all **10 firewalls** on the main route (sectors 1–5; the Dead Zone does not count) and
never get TRACED. When the Spammer goes down the HUD shows **FIREWALLS 10/10** and a hatch
opens right before the gateway. Jump over it for the normal ending, or drop in.

![The backdoor](docs/screenshots/spoiler-backdoor.png)

**Sector 8: SPAM NODE.** A green repeater room. Its firewalls take 6 arrows, and every jammer
you shoot floods a spam drone back into the air (RE-FLOOD!). At the end waits a MeshCore
contacts screen: pick **BLOCK SENDER** on the Evil Spammer and confirm it with 8 arrows.

| | |
|---|---|
| ![BLOCK SENDER](docs/screenshots/spoiler-block-sender.png) | ![INBOX ZERO](docs/screenshots/spoiler-inbox-zero.png) |

</details>


### How it works (for the curious)

- **Smooth scrolling with a double buffer:** two screens at `$4000`/`$4400`; the hidden one is
  redrawn a few rows at a time in each frame's spare time (the code watches the raster beam),
  and they swap when the scroll crosses a character. Raster IRQs split the HUD from the
  playfield.
- **Memory map:** code `$0810–$3FFF` · VIC bank 1 `$4000–$7FFF` (screens, sprites, charsets) ·
  data `$6800–$8FFF` · level map `$9000+` (up to 420 × 22) · second tune and texts
  `$B800–$C7FF` · secret-room buffer `$C800` · first tune `$E000` (under the KERNAL).
- **The overlay:** the code for the last two sectors doesn't fit in the resident 64K layout,
  so at start-up it is parked in the RAM **under the I/O chips** (`$D000–$DCFF`) and copied
  back into the room buffer (`$C800`) and the free end of the map buffer (`$AF20`) when
  sector 7 or 8 starts. Neither of those sectors has a secret room, and their maps are short.
- **Everything is generated:** levels, the title logo, the sprites and both tunes come from
  `tools/mrgen.py`, so the whole game rebuilds from text.


| Flag | Does |
|---|---|
| `AUTOPLAY` | the game plays itself (demo / soak testing) |
| `STARTLVL=n` | start in sector n+1 (0–7) |
| `STARTX=col` | start at a tower column |
| `TESTALL` | start with all seven secrets found |
| `NMFORCE`, `NMTEST` | force / unlock NIGHTMARE MESH |
| `FWTEST`, `BDTEST` | count all firewalls as hacked / walk into the backdoor |
| `HACKSCRIPT=1..3`, `FINSCRIPT=1..3` | scripted firewall hack / BLOCK SENDER: right code, wrong arrow, too slow |
| `WHEELTEST`, `WHEELSCRIPT=1..2` | the title-screen security check |
| `SHOWDROP`, `WALKTEST`, `MUSTEST`, `TESTENTRY` | room visits, scripted running, music toggle, name entry |

## Credits

- Original idea, Geekaboo character and the SDC Crew: **Geekaboo**
- Testing: **Meshgyver**
- Code: Claude, built together with Geekaboo
- Greets to Daytona, Meshgyver, Prik and all C64 lovers and MeshCore users.

**HACK THE PLANET!**

## License

[MIT](LICENSE) © 2026 Geekaboo / SDC Crew
