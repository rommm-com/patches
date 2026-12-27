# World 1: Bubbles and Rainbows

Version 3.2, 27 December 2026. A patch for Super Mario Bros. 3 in Super Mario All-Stars on the SNES. World 1 only, the easier test version.

**New in 3.2:** after a pause, a rainbow is whole again and a popping bubble shows its drops. In 3.1 parts of them were missing until the next room. If you have an older version, patch your original ROM again with version 3.2.

Ten blocks in World 1 used to hold a mushroom or a leaf. They now hold the bubble or the rainbow:

- **Bubble:** small Mario gets it. Bubbles carry him up and catch enemies.
- **Rainbow:** big Mario gets it. He can walk over it, and it hits enemies.

Five more blocks keep their flower for big Mario and give small Mario the bubble.

## Controls

- **Y** blows a bubble or throws a rainbow the way Mario is facing, on the ground or in the air. It’s the button for running and fireballs.
- **Hold B** when you land on a bubble or a rainbow, and Mario bounces up from it.
- **Hold B in the air and press Y**, and the bubble or rainbow appears close under his feet.

## Good to know

- A bubble flies four blocks ahead, then rises. It lasts almost 10 seconds. You can have 15 at once.
- A rainbow lasts almost 7 seconds. You can have 7 at once and throw two per second.
- Both change colour or blink before they disappear.
- Land on a bubble with an enemy in it to finish the enemy off. If you wait too long, it gets free again.
- Drop onto a rainbow from above, and it breaks and takes along what is below it.
- A hit takes only the skill, and Mario stays big. The next hit makes him small.
- The skill stays with you through pipes and into the next level. You lose it with a life, or when you take a fire flower.

## Which file

| Your game | Patch | CRC32 of the ROM | CRC32 of the patched game |
|---|---|---|---|
| Super Mario All-Stars (USA) | World 1 - Bubbles and Rainbows 3.2 - All-Stars (USA).bps | `925637C7` | `92ECAC01` |
| Super Mario All-Stars + Super Mario World (USA) | World 1 - Bubbles and Rainbows 3.2 - All-Stars + World (USA).bps | `F84305B1` | `C6A4FBC4` |

You need your own copy of the game. The patch holds only what we changed.

## Where the blocks are

Small Mario gets the bubble from all of these blocks.

| Place | Rainbow for big Mario | Fire flower for big Mario |
|---|---|---|
| Level 1-1 | 3 | |
| Level 1-2 | 2 | |
| Level 1-3 | 2, one of them a wooden block | |
| Level 1-4 | 1 | |
| Level 1-5 | | 1 |
| Level 1-6 | 1 | |
| Fortress | 1 | 1 |
| Room behind the castle | | 1 |
| Two smaller rooms on the map | | 1 each |

Coins, enemies and level layouts are as in the original.

## Limits

- World 1 only.
- Start the game fresh. Don’t load an old save state.
- The two skills can’t be put into the item box on the map.
- If your ROM has a 512-byte header, use Patchworks by rommm.com or patch in the browser. Other patchers haven’t been tried with it.

## Tested

All checks ran with both US editions.

**Version 3.2:**

- 228 single checks of the skills, all passed. New is the pause: rainbows, bubbles, popping bubbles and caught enemies look the same with and without a pause, picture for picture. In version 3.1 the scenes with rainbows and popping bubbles fail.
- 1,123 pauses at random moments in 217 rooms, about 248,000 pictures: the pictures of the skills stayed complete wherever the screen wasn’t dark. The MesenCE emulator shows the whole rainbow after a pause too.
- All 15 blocks, with small and big Mario and with the raccoon tail. They give the same as in 3.1.
- The first 18 seconds from power-on ask for the same sounds as 3.1.
- Flips 198 and Patchworks by rommm.com make exactly our game. Flips refuses the wrong ROM.
- RomPatcher.js 3.2.1 makes exactly the same game and refuses the wrong ROM and a damaged patch.

**Version 3.1.** Since then only the program of the skills has changed, and one place in the game now calls it after a pause. These were not repeated:

- Every note of the two new songs was compared with the score.
- The opening plays the same notes as the original, checked in MesenCE.
- The other games in the collection were compared with the original for the first 40 to 60 seconds. They ask for the same sounds in the same order.

**Not tested yet:**

- playing all of World 1 by hand from start to end
- a game with two players
- other emulators and a real console
- the other games in the collection beyond the first minute
