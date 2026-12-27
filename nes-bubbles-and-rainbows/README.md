# Bubbles, Rainbows and Sneakers (NES)

Version 1.1, 27 December 2026. A patch for Super Mario Bros. 3 on the NES, for the whole game.

The blocks that used to hold a leaf or a fire flower are now Lucky Blocks, in all eight worlds. Hit one as big Mario or in any suit, and three pictures spin above it. Then you get one of three extras, and you have to catch it:

- **Bubble:** blow bubbles, bounce on them and catch enemies in them.
- **Rainbow:** throw a rainbow and walk over it. It hits what it touches.
- **Sneakers:** Mario stops almost at once, on the ground, on ice and in the air.

Small Mario gets a mushroom from every Lucky Block.

## Controls

- **B** blows a bubble or throws a rainbow the way Mario is facing. It’s the button for running and fireballs.
- **Hold A** when you land on a bubble or a rainbow, and Mario bounces off. Without A, it breaks and he falls through.
- **Hold A in the air and press B**, and the bubble or rainbow appears close under his feet.
- **Two throws in the air**, bubbles and rainbows together. Then Mario has to touch the ground, a platform, water or a vine. A third press only makes a bump.
- The sneakers work by themselves. You can wear them together with the bubble or the rainbow.

## Good to know

- A rainbow lasts a second and a half and blinks before it goes. You can walk up on it from the ground.
- An empty bubble lasts four seconds and turns orange before it pops. A popping bubble takes its neighbours with it.
- Land on a bubble with an enemy in it to finish the enemy off. After ten seconds the bubble pops by itself, and two enemies come out, 1.4 times as fast. If there is no room for a second one, only one comes out.
- An enemy that stands unharmed under a new rainbow flickers and becomes two.
- The rainbow from the Lucky Block tries to run away. If it reaches a pit, it pours down into it.
- An extra replaces the suit Mario is wearing, such as fire or raccoon. A new suit takes the extra and the sneakers away again.
- A hit takes the extra and the sneakers, and Mario stays big. The next hit makes him small.
- The extras stay with you through pipes, levels and worlds. In a game for two, each player has their own.

## Different from the SNES version

- Two rainbows and six bubbles at a time. The SNES version allows seven rainbows.
- Sneakers show as dark, changing colours on Mario. There is no room for a picture of shoes.
- Escaped enemies are red where the room has red for them, otherwise they blink.
- Fewer colours, and no music of its own.
- Sneakers stop Mario a little later than on the SNES, most of all on ice.

## Which file

| Your game | Patch | CRC32 of the ROM |
|---|---|---|
| Super Mario Bros. 3 (USA, Rev 1) | Bubbles, Rainbows and Sneakers 1.1 - NES (USA, Rev 1).bps | `0B742B33` |

There is an IPS file with the same name for programs that can’t read BPS. IPS doesn’t check your ROM, so use BPS if you can. You need your own copy of the game.

## What stays the same

- Level layouts, coins and where enemies stand.
- The chests in the Toad Houses and the suits in them.
- Mario’s speed and jumps, as long as he wears no sneakers.

## Limits

- Leaves and fire flowers no longer come out of these blocks.
- Start the game fresh. Don’t load an old save state.
- If you throw all the time, crowded rooms slow down, most of all one room in World 6 and the tanks in World 8.
- Two rainbows at about the same height take turns on the screen, so they flicker. Many figures on one line can flicker too, most of all several bubbles.

## Tested

- 132 Lucky Blocks, with small and big Mario. Three of them sit on the ground, there only the raccoon tail was tried.
- All 410 rooms are built as in the original.
- Automatic play with constant throwing in the rooms of all eight worlds, 320,690 pictures: no crash. 0.5 percent of the pictures came late, as in version 1.0.
- 29 scenes for the rules and the looks of the extras.
- Without an extra, the game plays the same notes as the original in ten of eleven scenes. At the tanks in World 8 one sound comes a picture late.
- Two players, the duel, dying, game over and the warp whistle.
- 4,920 pictures in six rooms compared with the MesenCE emulator, position by position: five rooms are the same all the way. In the sixth, the game comes one picture late at one point there, so 109 pictures are shifted.
- Opened, changed and saved in Foundry 1.6. The saved game plays the same.
- Patchworks and Flips make the same game from the BPS and from the IPS file, RomPatcher.js from the BPS file.

**Not tested yet:**

- playing the whole game by hand
- the Lucky Blocks on the airships and one in a side room of 5-2
- a real NES
