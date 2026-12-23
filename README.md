# <img src="icon.png" alt="SNAPBATTLES logo" width="48"> SNAPBATTLES
Version: 0.18.1  
Author: notazurerl  
Download: https://github.com/azurepagegd/Snapbattles/releases/tag/latest  
Source: https://github.com/azurepagegd/Snapbattles/  
What it changes: Adds a first-person combat mode with throwable SD cards, marbles and magnets, fist fighting, health, new movement and multiplayer fights

A GDPatch mod for **SNAPTIC** that adds a combat mode: press a key, go first person and fight your friends with the game's own SD cards, marbles and magnets.

## Features

- Throw SD cards that stick, glass marbles that bounce and a magnet that explodes
- Fist fighting with jabs, strong punches and blocking
- First person with Anon's own body and arms
- 100 health, with a health bar, damage numbers and respawning at your last checkpoint
- Wall jumps, wall clinging, sliding, crouching and long jumps, all animated
- Keyboard, mouse and controller support with rebindable controls
- Multiplayer: fight other SNAPBATTLES players

## Requirements

- SNAPTIC with [GDPatch](https://gdpatch.dev/)
- Optional: [SnapticBase](https://github.com/xNasuni/SnapticBase) for the settings, keybinds and update button
- Optional: [SnapticMultiplayer](https://github.com/xNasuni/SnapticMultiplayer) to fight others

## Install

1. Create the folder `<SNAPTIC folder>\GDPatch\mods\sdshuriken\`
2. Extract the mod into it, so `gdpatch_mod.toml` is directly inside `sdshuriken`
3. Start the game, load a level and press **B**

To update, go to Mods > SNAPBATTLES > Check for updates in the main menu, press the button again to install, then restart the game. Without SnapticBase, delete the `sdshuriken` folder, download the new .zip file, and extract it to the mods folder. (`<SNAPTIC folder>\GDPatch\mods\sdshuriken\`)

## Controls

| Action | Key |
| --- | --- |
| Combat mode on / off | B |
| Throw / jab (hold to keep going) | G |
| Throw three / strong punch | V |
| Block with your fists (hold) | Right click |
| Shurikens / marbles / magnet / fists | 1 / 2 / 3 / 4 |
| Crouch, or slide while running | Ctrl |
| Long jump | Ctrl + Space in the air |
| Wall jump | Space next to a wall in the air |
| Wall cling | Move into a wall while falling |

Controls can be changed in the settings, where you can also add controller buttons. None are set at first. In combat mode you can't turn into a ball.

## Weapons

| Weapon | Damage | What it does |
| --- | --- | --- |
| SD card | 10 | Flies straight and sticks into what it hits |
| Marble | 5 | Bounces, and only hurts while it's fast |
| Magnet | 100 | Explodes after 5 seconds, with a 15 second cooldown |
| Jab | 7 | Quick, left and right in turn |
| Strong punch | 12 | Slower, and shoves harder |

- The magnet's blast reaches 9 metres and hurts you too.
- Blocking stops three quarters of the damage from punches in front of you, but not thrown things.

## Multiplayer

With SnapticMultiplayer, players who also have SNAPBATTLES can fight each other. Everyone should use the same version.

- Players without SNAPBATTLES can't see throws or take damage.
- The host doesn't need SNAPBATTLES.
- You can be hurt outside combat mode and while paused.

## Troubleshooting

Check `<SNAPTIC folder>\GDPatch\output.log` for lines starting with `[sdshuriken]`.

## Credits

- Made by **notazurerl**

SNAPBATTLES is a fan project, not affiliated with or endorsed by the developers of SNAPTIC.
