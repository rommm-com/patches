# Bubbles, Rainbows and Sneakers

Version 1.2, 28 December 2026. A patch for Super Mario Bros. 3 in Super Mario All-Stars on the SNES, for the whole game.

150 blocks in all eight worlds used to hold a leaf or a fire flower. Now they are Lucky Blocks. Hit one as big Mario or in any suit, and three pictures spin above it. Then you get one of them, and you have to catch it. There are four extras, and each block has three of them:

- **Bubble:** blow bubbles, bounce on them and catch enemies in them.
- **Rainbow:** throw a rainbow and walk over it. It hits what it touches.
- **Sneakers:** colourful shoes. Mario stops almost at once, on the ground, on ice and in the air.
- **Bounce Boots:** yellow boots on springs, for high and very long jumps.

Small Mario gets a mushroom from every Lucky Block.

## Controls

- **Y** blows a bubble or throws a rainbow the way Mario is facing. It’s the button for running and fireballs.
- **Hold B** when you land on a bubble or a rainbow, and Mario bounces off. Without B, it breaks and he falls through.
- **Hold B in the air and press Y**, and the bubble or rainbow appears close under his feet.
- **Two throws in the air**, bubbles and rainbows together. Then Mario has to touch the ground, a platform, water or a vine.
- The sneakers work by themselves. You can wear them together with the bubble or the rainbow.
- **Hold B to jump with the Bounce Boots**, and Mario flies high and far. A short press is still a small hop.
- **Run at full speed**, and the springs become stilts. Mario strides over Goombas, Koopas and other small enemies on the ground.
- **After a deep fall** the springs throw him up again. Hold Down to stay put.

## Good to know

- The block shows the same three extras every time. The next block may have others. The first block of 1-1 has the Bounce Boots, the bubble and the rainbow.
- The Bounce Boots hop away from the block in high jumps. Any Mario can wear them, and he keeps his suit.
- Large enemies, Piranha Plants and shots still hit him on the stilts. With a shell in his hands and in the frog suit there are no stilts.
- You can wear the Bounce Boots together with the bubble or the rainbow. Sneakers and Bounce Boots take each other’s place.
- A rainbow lasts a second and a half and blinks before it goes. You can walk up on it from the ground.
- The rainbow from the block tries to get away. If it falls into a pit, it pours down and is gone.
- An empty bubble lasts four seconds and turns orange before it pops. A popping bubble takes its neighbours with it.
- Land on a bubble with an enemy in it to finish the enemy off. After ten seconds the bubble pops by itself, and two enemies come out. They are red and 1.4 times as fast. In a few rooms they blink instead of turning red.
- An enemy that stands unharmed under a new rainbow flickers and becomes two.
- The bubble, the rainbow and the sneakers replace the suit Mario is wearing, such as fire or raccoon. A new suit takes them away again. The Bounce Boots leave his suit alone and stay on when he changes it.
- A hit takes the extra and the shoes, and Mario stays big. The next hit makes him small.
- The extras stay with you through pipes, levels and worlds. In a game for two, each player has their own.

## Which file

| Your game | Patch | CRC32 of the ROM |
|---|---|---|
| Super Mario All-Stars (USA) | Bubbles, Rainbows and Sneakers 1.2 - All-Stars (USA).bps | `925637C7` |
| Super Mario All-Stars + Super Mario World (USA) | Bubbles, Rainbows and Sneakers 1.2 - All-Stars + World (USA).bps | `F84305B1` |

You need your own copy of the game. The patch holds only what we changed.

## Where the Lucky Blocks are

How many blocks each world has, and how many of them can give each extra:

| World | Blocks | Bubble | Rainbow | Sneakers | Bounce Boots |
|---|---|---|---|---|---|
| 1 | 15 | 10 | 13 | 13 | 9 |
| 2 | 17 | 11 | 14 | 13 | 13 |
| 3 | 26 | 21 | 14 | 24 | 19 |
| 4 | 10 | 8 | 6 | 9 | 7 |
| 5 | 23 | 20 | 15 | 16 | 18 |
| 6 | 25 | 20 | 22 | 15 | 18 |
| 7 | 19 | 13 | 13 | 16 | 15 |
| 8 | 15 | 11 | 10 | 13 | 11 |

Both editions have them in the same places. Six of the blocks sit low on the ground. As in the original, small Mario hits them from below and big Mario needs the raccoon tail.

## What stays the same

- Level layouts, coins and where enemies stand.
- The chests in the Toad Houses. They still hold what they held before.
- Mario’s speed and jumps, as long as he wears neither sneakers nor Bounce Boots.

## Limits

- Leaves and fire flowers no longer come out of these 150 blocks.
- Start the game fresh. Don’t load an old save state.
- The extras can’t be put into the item box on the map.
- The big hammer brother can’t be caught in a bubble. The bubble hits him like a fireball.
- Very busy places can stutter a little when you throw all the time.
- If your ROM has a 512-byte header, use Patchworks by rommm.com or patch in the browser. Flips and RomPatcher.js haven’t been tried with it.

## Tested

All checks ran in both US editions.

**Version 1.2:**

- 392 single checks of the extras, all passed. New are the Bounce Boots in every suit, their springs, stilts and sounds, and the four extras of the Lucky Blocks.
- The test went to every Lucky Block with small and big Mario. In 107 of the 150 blocks the picture that stayed was the extra Mario got. In 12 more the right three pictures came, but the extra got away. In one he stood in the extra and had it before its last picture showed. The other 30 were out of reach for the test. They use the same program.
- 2,441 pictures of World 1-1, from the start until shortly before the goal and with a pause, match the MesenCE emulator picture for picture. They were played with buttons alone: a mushroom from the first Lucky Block, a rainbow from the next one.
- Automatic play with constant throwing or with the boots on in 220 rooms, 594,000 pictures per edition: no crash. Pictures come late about as often as in 1.1.
- Automatic play in the rooms where Mario fell into a pit: no crash.
- The opening asks for the same sounds as the original.
- Flips 198 makes exactly our game and refuses the wrong ROM.
- RomPatcher.js 3.2.1 makes exactly the same game and refuses the wrong ROM and a damaged patch.

**Version 1.1.** These were not repeated:

- 4,466 pauses at random moments in 217 rooms, about 980,000 pictures: the pictures of the extras stayed complete wherever the screen wasn’t dark.

**Version 1.0.** These were not repeated:

- The other games in the collection were compared for the first 80 seconds: Super Mario Bros. and The Lost Levels are the same in every picture. In the other games single pictures or notes shift slightly.
- Chests in the Toad Houses, a game for two, and the way from the World 1 castle over the airship and the king to World 2.

**Not tested yet:**

- playing the whole game by hand from start to end
- the way over the king from Worlds 2 to 7
- other emulators and a real console
