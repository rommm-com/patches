# Patches by rommm.com

Our own changes to old games, as BPS patches. The NES patch also comes as IPS. A patch holds only what we changed. You need your own copy of the game.

| Patch | Console | Version | Covers | Changes |
|---|---|---|---|---|
| [Bubbles, Rainbows and Sneakers](bubbles-rainbows-and-sneakers/README.md) | SNES | **1.2** | the whole game | [Changelog](bubbles-rainbows-and-sneakers/CHANGELOG.md) |
| [World 1: Bubbles and Rainbows](world-1-bubbles-and-rainbows/README.md) | SNES | **3.2** | World 1, the easier test version | [Changelog](world-1-bubbles-and-rainbows/CHANGELOG.md) |
| [Bubbles, Rainbows and Sneakers](nes-bubbles-and-rainbows/README.md) | NES | **1.1** | the whole game | [Changelog](nes-bubbles-and-rainbows/CHANGELOG.md) |

## Bubbles, Rainbows and Sneakers

![Cover with bubbles, a rainbow, a colourful shoe and a yellow boot on a spring](bubbles-rainbows-and-sneakers/cover.png)

For the third game in the Super Mario All-Stars collection on the SNES, US version. All eight worlds. Version 1.2.

150 blocks that held a leaf or a fire flower are now Lucky Blocks. Three pictures spin above the block, and you get one of them: the bubble, the rainbow, the sneakers or the Bounce Boots. You get two throws in the air, then Mario has to land.

**Version 1.2** brings the Bounce Boots, yellow boots on springs for high and very long jumps. At full speed the springs become stilts, and Mario strides over small enemies. If you have an older version, patch your original ROM again.

| Your game | Patch | CRC32 of the ROM |
|---|---|---|
| Super Mario All-Stars (USA) | [Bubbles, Rainbows and Sneakers 1.2 - All-Stars (USA).bps](bubbles-rainbows-and-sneakers/Bubbles%2C%20Rainbows%20and%20Sneakers%201.2%20-%20All-Stars%20%28USA%29.bps) | `925637C7` |
| Super Mario All-Stars + Super Mario World (USA) | [Bubbles, Rainbows and Sneakers 1.2 - All-Stars + World (USA).bps](bubbles-rainbows-and-sneakers/Bubbles%2C%20Rainbows%20and%20Sneakers%201.2%20-%20All-Stars%20%2B%20World%20%28USA%29.bps) | `F84305B1` |

Controls, the list of blocks and what was tested are in [its own README](bubbles-rainbows-and-sneakers/README.md).

## World 1: Bubbles and Rainbows

For the third game in the Super Mario All-Stars collection on the SNES, US version. Version 3.2.

Ten blocks in World 1 used to hold a mushroom or a leaf. They now hold the bubble or the rainbow:

- Small Mario gets the bubble. You blow bubbles, jump on them and ride them up.
- Big Mario gets the rainbow. You throw it and walk up on it.

Five more blocks keep their flower for big Mario and give small Mario the bubble. If you get hit you lose the skill but stay big. Coins, enemies and level layouts are as in the original.

**Version 3.2** repairs the pictures after a pause: in 3.1 a rainbow lost a piece until the next room. If you have an older version, patch your original ROM again with version 3.2.

Pick the file that fits your cartridge:

| Your game | Patch | CRC32 of the ROM |
|---|---|---|
| Super Mario All-Stars (USA) | [World 1 - Bubbles and Rainbows 3.2 - All-Stars (USA).bps](world-1-bubbles-and-rainbows/World%201%20-%20Bubbles%20and%20Rainbows%203.2%20-%20All-Stars%20%28USA%29.bps) | `925637C7` |
| Super Mario All-Stars + Super Mario World (USA) | [World 1 - Bubbles and Rainbows 3.2 - All-Stars + World (USA).bps](world-1-bubbles-and-rainbows/World%201%20-%20Bubbles%20and%20Rainbows%203.2%20-%20All-Stars%20%2B%20World%20%28USA%29.bps) | `F84305B1` |

## NES: Bubbles, Rainbows and Sneakers

![Cover with bubbles, a rainbow and a colourful shoe](nes-bubbles-and-rainbows/cover.png)

For Super Mario Bros. 3 on the NES, US version, Rev 1. All eight worlds. Version 1.1.

The blocks that held a leaf or a fire flower are now Lucky Blocks here, too. You get the bubble, the rainbow or the sneakers. **B** throws, and with **A** held you bounce off.

**Version 1.1** brings the Lucky Block and the sneakers. A rainbow now trickles away grain by grain, where version 1.0 lost whole blocks. If you have version 1.0, patch your original ROM again.

- Up to six bubbles and two rainbows at a time. Many of them close together flicker.
- If you throw all the time, crowded rooms slow down.
- Nobody has played the whole game through yet, and it hasn't been tried on a real NES.

| Your game | Patch | CRC32 of the ROM |
|---|---|---|
| Super Mario Bros. 3 (USA, Rev 1) | [BPS](nes-bubbles-and-rainbows/Bubbles%2C%20Rainbows%20and%20Sneakers%201.1%20-%20NES%20%28USA%2C%20Rev%201%29.bps) or [IPS](nes-bubbles-and-rainbows/Bubbles%2C%20Rainbows%20and%20Sneakers%201.1%20-%20NES%20%28USA%2C%20Rev%201%29.ips) | `0B742B33` |

Take the BPS file if you can. It checks that you have the right game, an IPS file can't. Controls and what was tested are in [its own README](nes-bubbles-and-rainbows/README.md), every changed address is in the [notes](nes-bubbles-and-rainbows/Bubbles%2C%20Rainbows%20and%20Sneakers%201.1%20-%20NES%20%28USA%2C%20Rev%201%29%20-%20ASM%20notes.txt).

Earlier versions of all patches are in their `older-versions` folders.

## How to use a patch

1. Open [Patchworks](https://github.com/rommm-com/patchworks) or any other patcher that takes BPS files, for example Flips or RomPatcher.js.
2. Pick the patch and your ROM.
3. Play the new file in an emulator or from a flash cartridge.

## Please don't

Don't ask for ROMs or post links to them here. We remove both.

## Licence

Our changes are under the [MIT licence](LICENSE). It covers our work, not the games. The games and their names belong to their owners, and we have no connection to them.

Questions: hello@rommm.com, or open an issue.
