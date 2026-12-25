# Game files: what to copy and which versions work

[Español](GAME-FILES.es.md) · [Back to oUnZe Hexen II](../README.md)

The port includes no game data: you copy it from your own copy (Steam, GOG or the original discs). Unzip the port at the
root of the SD card first, then add the files below. Windows programs (`.exe`, `.dll`) are never used.

"Checked" means that the maintainer's own console was set up with exactly these files. "Should work" means that the engine
supports them, but nobody has tried them on this port: if you do, tell us how it went.

Everything goes in `sdmc:/switch/hexen2/`. The engine needs **version 1.11** of the game.

| Copy | To | Size of the checked file |
| --- | --- | --- |
| `data1/pak0.pak` | `sdmc:/switch/hexen2/data1/` | 22,704,056 bytes |
| `data1/pak1.pak` | the same folder | 75,601,170 bytes |
| `data1/progs.dat`, `progs2.dat`, `hexen.rc`, `strings.txt` | the same folder | **Do not forget these:** the game does not start without `progs.dat` |
| `music/` (GOG) | `sdmc:/switch/hexen2/data1/music/` | Optional |

- **GOG and Steam** sell version 1.11. GOG's also includes the CD music.
- **An original CD** has version 1.03 (`pak0.pak` of 21,714,275 bytes). Copy it anyway: the launcher offers to update it on the
  console with X. This path has had less testing.
- **Portal of Praevus**, the expansion, is not sold today. It comes from its CD: copy the `portals` folder with `pak3.pak`,
  `progs.dat`, `hexen.rc`, `strings.txt`, `puzzles.txt`, `infolist.txt` and `default.cfg`. Checked.
