# Bubbles, Rainbows and Sneakers

Version 1.0, 27 December 2026. A patch for Super Mario Bros. 3 in Super Mario All-Stars on the SNES, for the whole game.

150 blocks in all eight worlds used to hold a leaf or a fire flower. Now they are Lucky Blocks. Hit one as big Mario or in any suit, and three pictures spin above it. Then you get one of three extras, and you have to catch it:

- **Bubble:** blow bubbles, bounce on them and catch enemies in them.
- **Rainbow:** throw a rainbow and walk over it. It hits what it touches.
- **Sneakers:** colourful shoes. Mario stops almost at once, on the ground, on ice and in the air.

Small Mario gets a mushroom from every Lucky Block.

## Controls

- **Y** blows a bubble or throws a rainbow the way Mario is facing. It’s the button for running and fireballs.
- **Hold B** when you land on a bubble or a rainbow, and Mario bounces off. Without B, it breaks and he falls through.
- **Hold B in the air and press Y**, and the bubble or rainbow appears close under his feet.
- **Two throws in the air**, bubbles and rainbows together. Then Mario has to touch the ground, a platform, water or a vine.
- The sneakers work by themselves. You can wear them together with the bubble or the rainbow.

## Good to know

- A rainbow lasts a second and a half and blinks before it goes. You can walk up on it from the ground.
- An empty bubble lasts four seconds and turns orange before it pops. A popping bubble takes its neighbours with it.
- Land on a bubble with an enemy in it to finish the enemy off. After ten seconds the bubble pops by itself, and two enemies come out. They are red and 1.4 times as fast. In a few rooms they blink instead of turning red.
- An enemy that stands unharmed under a new rainbow flickers and becomes two.
- An extra replaces the suit Mario is wearing, such as fire or raccoon. A new suit takes the extra and the sneakers away again.
- A hit takes the extra and the sneakers, and Mario stays big. The next hit makes him small.
- The extras stay with you through pipes, levels and worlds. In a game for two, each player has their own.

## Which file

| Your game | Patch | CRC32 of the ROM |
|---|---|---|
| Super Mario All-Stars (USA) | Bubbles, Rainbows and Sneakers 1.0 - All-Stars (USA).bps | `925637C7` |
| Super Mario All-Stars + Super Mario World (USA) | Bubbles, Rainbows and Sneakers 1.0 - All-Stars + World (USA).bps | `F84305B1` |

You need your own copy of the game. The patch holds only what we changed.

## Where the Lucky Blocks are

| World | Blocks |
|---|---|
| 1 | 15 |
| 2 | 17 |
| 3 | 26 |
| 4 | 10 |
| 5 | 23 |
| 6 | 25 |
| 7 | 19 |
| 8 | 15 |

Both editions have them in the same places. Six of the blocks sit low on the ground. As in the original, small Mario hits them from below and big Mario needs the raccoon tail.

## What stays the same

- Level layouts, coins and where enemies stand.
- The chests in the Toad Houses. They still hold what they held before.
- Mario’s speed and jumps, as long as he wears no sneakers.

## Limits

- Leaves and fire flowers no longer come out of these 150 blocks.
- Start the game fresh. Don’t load an old save state.
- The extras can’t be put into the item box on the map.
- The big hammer brother can’t be caught in a bubble. The bubble hits him like a fireball.
- Very busy places can stutter a little when you throw all the time.
- If your ROM has a 512-byte header, use Patchworks by rommm.com or patch in the browser. Flips and RomPatcher.js haven’t been tried with it.

## Tested

All checks ran in both US editions.

- All 150 Lucky Blocks, with small and big Mario.
- 600 draws from the Lucky Block: 186 rainbows, 205 bubbles, 209 sneakers.
- Automatic play with constant throwing in 248 rooms, 2.2 million pictures per edition: no crash. 0.04 percent of the pictures came late.
- 300 single checks of the extras, all passed. Three scenes match the MesenCE emulator picture for picture.
- The opening, from power-on to the start button, plays the same notes as the original. The other games in the collection were compared for the first 80 seconds: Super Mario Bros. and The Lost Levels are the same in every picture. In the other games single pictures or notes shift slightly.
- Chests in the Toad Houses, a game for two, and the way from the World 1 castle over the airship and the king to World 2.
- Flips 198 and RomPatcher.js 3.2.1 make exactly the same game, and both refuse the wrong ROM.

**Not tested yet:**

- playing the whole game by hand from start to end
- the way over the king from Worlds 2 to 7
- other emulators and a real console
