## Bubbles and Rainbows (NES)

- **Made for:** Super Mario Bros. 3 (USA, Rev 1), 393,232 bytes, CRC32 0B742B33
- **Result:** 524,304 bytes, CRC32 C2D2FFE3
- **Addresses:** place in the cartridge, then the offset in the file
- **Written by:** Rommm’s Game Editor
- **In short:** 10 hijacks, 84 bytes of the game changed, 140,783 bytes added
- **Complete:** every changed byte is part of a line below

### Hijacks

Code of the game that now leads into new code.

```
  bank 00 +$09C2  0x0009D2       3  JSR $9FE4     every object, before it acts
  bank 00 +$19E9  0x0019F9       3  JMP $D9EC     a hit that would cost the suit
  bank 08 +$124C  0x01125C       3  JSR $8E81     the camera asks whether it may leave the ground
  bank 10 +$1FFD  0x02200D       3  JMP $B9ED     end of the bank: way into its part (runner)
  bank 12 +$1FFD  0x02600D       3  JMP $B9A8     end of the bank: way into its part (arcs)
  bank 19 +$1FFD  0x03400D       3  JMP $B520     end of the bank: way into its part (bubbles)
  bank 1A +$1FFD  0x03600D       3  JMP $B521     end of the bank: way into its part (pictures)
  bank 1B +$1FFD  0x03800D       3  JMP $B9CA     end of the bank: way into its part (items)
  bank 1E +$0E7E  0x03CE8E       3  JMP $8E93     pause: goes past the routine that lies in its idle bytes
  bank 1E +$0F1E  0x03CF2E       3  JSR $9FB7     every frame, behind the last picture
```

### Values

Numbers of the game that are new.

```
  head +$05  0x000005       1  $20           banks of pictures in the cartridge
```

### Tables and code

Rewritten where they lie.

```
  bank 00 +$19EC  0x0019FC      32  a hit: the skill goes first, the size stays
  bank 08 +$17EC  0x0117FC      25  blocks that hold a flower or a leaf: ask what comes out
  bank 1E +$0E81  0x03CE91       7  bubbles and rainbows: the camera follows the player up as it does in flight
```

### Freespace

New code and data where the game has nothing.

```
  bank 10 +$19ED  0x0219FD   1,344  bubbles and rainbows: the rainbow extra that walks on small arcs
  bank 12 +$19A8  0x0259B8   1,620  bubbles and rainbows: the arcs the player throws and walks on
  bank 19 +$1520  0x033530   2,780  bubbles and rainbows: throwing bubbles, standing and jumping on them
  bank 1A +$1521  0x035531   2,595  bubbles and rainbows: drawing of bubbles, arcs and extras
  bank 1B +$19CA  0x0379DA   1,368  bubbles and rainbows: what a block lets out, and the bubble extra
  bank 1E +$1FB7  0x03DFC7      70  bubbles and rainbows: runs behind every frame and calls the other banks
  bank 30 +$0000  0x060010 131,072  pictures of bubbles, arcs and extras, the rest of the new banks is empty
```
