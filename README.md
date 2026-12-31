<p align="center"><img src="docs/images/banner.svg" alt="Rampage Forge, level editor for Redneck Rampage" width="100%"></p>

**Rampage Forge** is a Windows level editor for *Redneck Rampage* (1997). Draw rooms on a plan, walk through them in 3D with the game's own textures, and press **F5** to play your map in the real game. It makes solo, co-op and Redneck Match maps.

One signed `.exe`. Nothing to install. English and French.

**[Download the latest release](../../releases/latest)**

![Drawing rooms and placing enemies](docs/images/build.gif)

## What it does

- **Plan and 3D side by side.** Every change shows up in both at once.
- **Rooms connect by themselves.** Draw next to a room and the opening is made. Draw inside one and it is split.
- **Paint in 3D.** Ctrl + click applies a texture. The wheel moves floors, ceilings and objects.
- **Objects by name.** Billy Ray, Coots, Hulks, weapons, booze, keys and effects, with pictures.
- **Learn from the original levels.** Open a copy of any level straight from your own game.
- **Map check.** Finds missing starts, crossing walls, broken links and lone teleporters. Click a line to go there.
- **Undo up to 200 steps**, autosave, and a `.bak` copy at every save.

![Raising a floor and painting walls in 3D](docs/images/paint.gif)

## Multiplayer

Choose **Co-op** or **Redneck Match** in the Play panel. Rampage Forge counts the player starts and can place 8 of them for you, spread over the map. You can then:

- test the map alone against 1 to 7 bots,
- host it for 2 to 8 players, or join a friend by IP address.

Every player opens the same `.MAP` file in Rampage Forge first. The host starts, then the others join. Over the internet, the host must open the chosen UDP port (213 by default).

![Placing eight player starts](docs/images/multiplayer.gif)

## The sample maps in the real game

![The sample maps running in Redneck Rampage](docs/images/in-game.gif)

`samples/FARM.MAP` is a small solo and co-op map with a working door and an exit. `samples/ARENA.MAP` is a Redneck Match arena.

## Requirements

- Windows 10 or 11, 64-bit, with OpenGL 3.3
- Your own copy of Redneck Rampage, for example the Steam release. **No game file is included.**
- Testing and hosting use the DOSBox that comes with the Steam version

## Quick start

1. Download `RampageForge-1.0.0-win64.zip`, unzip it and start `RampageForge.exe`.
2. The Steam folder is found automatically. If not, choose the folder that contains `REDNECK.GRP`.
3. Press **Ctrl + N** and pick a starting point: empty room, solo farm or Redneck Match arena.
4. Press **R** and drag to add a room.
5. Press **F5** to play.

Use file names of 8 letters or less. The DOS game cannot load longer ones.

## Controls

| Plan | |
|---|---|
| Right or middle drag | Pan |
| Wheel | Zoom |
| V, D, R, C, L, T, P | Select, draw, room, round, cut, object, start |
| Double click a wall | Add a point |
| Double click a sector, or M | Move the 3D camera there |
| Enter, Backspace, Esc | Finish, remove a point, cancel |
| J | Join two selected sectors |
| , and . | Rotate objects |

| 3D view | |
|---|---|
| Right drag + W A S D | Look and fly. Shift is faster |
| Wheel | Move a floor, ceiling or object |
| Ctrl + wheel | Brightness |
| Ctrl + click | Paint the current texture |
| Middle click | Pick a texture |
| Arrows, Shift + arrows | Move or scale the selected texture |
| PgUp, PgDn | Slope a floor or ceiling |
| X, F | Align neighbours, mirror |

![Rampage Forge with an original level open](docs/images/editor.png)

## Files written in the game folder

The original levels and scripts are never changed. Rampage Forge adds these files when you test or host:

| File | Purpose |
|---|---|
| `FORGE.MAP` | The map being tested |
| `FORGE.CON`, `FORGEU.CON` | Private scripts, only used to host or join |
| `COMMIT.DAT` | The game's network settings. The first version is kept as `COMMIT.RRF` |

## Known limits

- Route 66 textures can be used for editing (Game menu), but F5 runs the original game, so test those maps from the Route 66 launcher.
- Moving parts such as swinging doors and elevators are set up by hand with tags and effectors. The lift-up door is a single choice in the sector list.
- Engine limits: 1024 sectors, 8192 walls, 4096 sprites.

## Digital signature

`RampageForge.exe` is signed by **AaronStanley**. The program checks its own signature when it starts and refuses to run if the file was changed.

The certificate is self-signed, so Windows shows "Unknown publisher" and SmartScreen may ask for confirmation. To check a download, right click the file, then Properties, Digital Signatures. The certificate thumbprint shown by Windows (SHA-1) must be `088AFF1A3F45906BA6219628EDCD736B4128D25D`. Its SHA-256 fingerprint is:

```
cfda36fadc8bc5dac16ba931026df40f0c831832e971c88a725ea5a753b71253
```

File hashes are in [`release/SHA256SUMS.txt`](release/SHA256SUMS.txt).

## License

Copyright © 2026 AaronStanley. All rights reserved. Free to use. Modifying or redistributing changed versions is not allowed. See [LICENSE.txt](LICENSE.txt). The maps you create are yours.

Rampage Forge is an unofficial fan tool. Redneck Rampage and its artwork belong to their respective owners. Third-party notices: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
