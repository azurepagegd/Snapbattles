# <img src="data/gdpatch/mods/sdshuriken/icon.png" alt="SNAPBATTLES logo" width="48"> SNAPBATTLES

Version: 0.17.4  
Author: notazurerl  
Download: https://github.com/azurepagegd/Snapbattles/releases/latest  
Source: https://github.com/azurepagegd/Snapbattles  
What it changes: Adds a first-person combat mode with throwable SD cards, marbles and magnets, fist fighting, health, wall jumps, sliding and crouching, alone or with the Multiplayer mod

A GDPatch mod for **SNAPTIC** that adds a combat mode: go first person, throw the game's SD cards like shurikens, and fight your friends.

## Features

- Three things to throw: SD cards that stick, glass marbles that bounce, and a magnet that explodes
- Fist fighting, with quick jabs, strong punches and blocking
- Your own body in first person: look down and you see Anon
- 100 health, with a health bar and damage numbers
- Wall jumps, wall clinging, sliding, crouching and long jumps
- Animations for crouching, sliding, wall clings, long jumps, throws and punches, which other players see too
- Fight other players with the Multiplayer mod
- Keyboard and controller binds, with a warning when SNAPTIC already uses a key
- Settings in the pause menu
- Built-in update button

## Requirements

- SNAPTIC with [GDPatch](https://gdpatch.dev/)
- Optional: [SnapticBase](https://github.com/xNasuni/SnapticBase) for the settings, keybinds and update button
- Optional: [Multiplayer](https://github.com/xNasuni/SnapticMultiplayer) to fight other players

## Install

1. Create the folder `<SNAPTIC folder>\GDPatch\mods\sdshuriken\`
2. Extract the mod into it, so `gdpatch_mod.toml` is directly inside `sdshuriken`
3. Start the game, load a level and press `B`

To update, go to Mods > SNAPBATTLES > Check for updates in the main menu. If there's a newer version, press the button again to install it, then restart the game. Without SnapticBase, delete the `sdshuriken` folder and install the new .zip file the same way as above.

## Controls

| Default key | Action |
|---|---|
| `B` | Combat mode on / off |
| `G` | Throw or punch (hold to keep going) |
| `V` | Throw three at once, or a strong punch |
| Right click (hold) | Block with your fists |
| `1` `2` `3` `4` | Pick shurikens, marbles, the magnet or fists |
| `Ctrl` | Crouch, or slide while running |
| `Ctrl` + `Space` in the air | Long jump, same as SNAPTIC's `C` + `Space` |
| Jump, next to a wall in the air | Wall jump |
| Move into a wall while falling | Wall cling |

Everything except `B` only works in combat mode, and you can't turn into a ball during it.

Crouching and sliding make you shorter, so you fit under low gaps and throws can go over you. You stay down until there's room to stand.

If the tilting view bothers you, turn off "View tilt and hand sway" in the settings. To hide your body in first person, turn off "Show your body in first person".

To remove the SNAPBATTLES button from the pause menu, turn off "Show button in the pause menu" in Mods > SNAPBATTLES > Settings. You can turn it back on there.

To change the keys or add controller binds, open the Keybinds tab from SNAPBATTLES in the pause menu, or from Mods > SNAPBATTLES > Settings. Controller binds are empty until you set them.

## Weapons

| Weapon | Damage | What it does |
|---|---|---|
| SD card | 10 | Flies straight and sticks into whatever it hits |
| Marble | 5 | Bounces and rolls, and only hurts while it's moving fast |
| Magnet | 100 | Sticks, pulls loose things in and explodes after 5 seconds |
| Fists, jab | 7 | Quick, left and right in turn |
| Fists, strong punch | 12 | Slower, and shoves harder |

The magnet kills anyone within 9 metres, you included, and has a 15 second cooldown. Blocking takes away three quarters of a punch's damage, as long as you face it. It doesn't help against thrown things. Your own cards and marbles don't hurt you. At 0 health you respawn at your last checkpoint after 5 seconds.

## Multiplayer

There's nothing to set up. Everyone who wants to fight needs SNAPBATTLES and the Multiplayer mod, and should use the same version of SNAPBATTLES. The host doesn't need SNAPBATTLES. Players without it can't see throws or take damage.

You can be hurt outside combat mode and while paused.

## Troubleshooting

Check `<SNAPTIC folder>\GDPatch\output.log` for lines starting with `[sdshuriken]`. When the mod is working, you should see `[sdshuriken] loaded`. When another player has it too, you should see `[sdshuriken] player ... has the mod too`.

If the update button says "Couldn't check", hover over it to see why.

## Credits

- Made by **notazurerl**

SNAPBATTLES is a fan project, not affiliated with or endorsed by the developers of SNAPTIC.
