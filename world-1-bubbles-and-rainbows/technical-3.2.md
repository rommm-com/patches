What this patch changes in Super Mario Bros. 3, for people who read it or combine it with work of their own. Both releases get the same features. Their addresses differ, so each has its own list.

The game is described, never quoted: addresses, sizes, purposes, and values only where they are new.

**New in 3.2:** the pause sends its letters into sprite characters $1C0 to $1FF. When it ends, the game puts back only its own pictures. Character $1DF belongs to the rainbow and the drops of a popping bubble, so it was lost until the next room. The new hijack behind that transfer sends the pictures of the extras again in the same picture break. The block of the extras is 110 bytes longer and has moved from $60:A300 to $61:9100. Its old place is empty.

**The other games of the collection** share the sound program, which has five new noises. In version 3.1, played from power-on with the same input as the original for 40 to 60 seconds each, Super Mario Bros., The Lost Levels, Super Mario Bros. 2 and Super Mario World sent the same sound commands in the same order. This was not repeated for 3.2, where the sound program is the same. Their endings and most of their later worlds have not been played.

**The block of the extras** also holds the code of a third one, a shoe. No block of this patch lets it out.

## All-Stars + World (USA)

- **Made for:** Super Mario All-Stars + Super Mario World (USA), 2,621,440 bytes, CRC32 F84305B1
- **Result:** 4,194,304 bytes, CRC32 C6A4FBC4
- **Addresses:** $bank:address in LoROM, then the offset in the file without the header of old copiers
- **Written by:** Rommm’s Game Editor
- **In short:** 23 hijacks, 19 pointers, 3,995 bytes of the game changed, 43,098 bytes added, 18,083 of them taken from other places of the game
- **Complete:** every changed byte is part of a line below

### Hijacks

Code of the game that now leads into new code.

```
  $20:8ECE  0x100ECE       4  JSL $61:9168  every picture while a door opens or closes
  $20:8EDE  0x100EDE       4  JSL $61:9201  a door has closed, before the picture fades
  $20:8F0A  0x100F0A       4  JSL $61:9168  every frame of play, once the pictures of all objects are made
  $20:9A37  0x101A37       6  JSL $61:92A6  a room begins and names its song
  $20:F7E9  0x1077E9       6  JSL $61:9DB1  behind a transfer that play asks for by itself, such as the letters of the pause
  $23:C08A  0x11C08A       4  JSL $61:9380  the player is drawn
  $23:C49C  0x11C49C       6  JSL $61:92F0  the player gets his colours
  $23:D17E  0x11D17E       6  JSL $61:935D  the camera asks whether it may leave the ground
  $23:D648  0x11D648       6  JSL $60:A080  a block is hit: what it does
  $23:DA2E  0x11DA2E       4  JSL $61:9254  a slope under the player's feet
  $27:9086  0x139086       5  JSL $60:A230  every frame, behind the last object
  $27:9115  0x139115       4  JSL $61:93B7  every object, before it acts
  $27:A4E0  0x13A4E0       5  JSL $61:9268  a hit that nothing protects the player from
  $27:B2BB  0x13B2BB       4  JSL $61:921D  the button that throws, ahead of the ball of fire
  $28:89BC  0x1409BC       4  JSL $60:A150  a block lets its object out
  $28:89F7  0x1409F7       5  JSL $60:A1A0  the object of a block gets its height
  $28:912F  0x14112F       4  JSL $61:9B6C  what comes out of a wood block
  $28:940F  0x14140F      20  JSL $60:FC23  the room behind the scenery: addresses of its data
  $29:9B3B  0x149B3B       5  JSL $60:A160  the enemy list is read on, sideways
  $29:9E32  0x149E32       5  JSL $60:A180  the enemy list is read on, upwards
  $29:C0F9  0x14C0F9       5  JSL $22:F474  the airship is entered: bank of its enemy list
  $29:E1F9  0x14E1F9       5  JSL $22:F480  pipe into the goal area of a world: bank of its enemy list
  $29:EB42  0x14EB42       4  JSL $60:A2B0  a room takes in its enemy list
```

### Pointers

Addresses that now name another place.

```
  $21:D7F5  0x10D7F5       3  -> $21:FEAF   enemies of the airship of world 1
  $21:D8F3  0x10D8F3       3  -> $21:FD72   enemies of 1-1
  $21:D8F9  0x10D8F9       3  -> $21:FDAA   enemies of 1-2
  $21:D8FC  0x10D8FC       3  -> $21:FDE2   enemies of 1-3
  $21:D902  0x10D902       3  -> $21:FE17   enemies of world 1, start
  $21:D90B  0x10D90B       3  -> $21:FE3D   enemies of 1-4
  $21:D911  0x10D911       3  -> $21:FE78   enemies of world 1, stop at column 4, row 6; world 1, stop at column 8, row 8
  $21:D914  0x10D914       3  -> $21:FE83   enemies of world 1, fortress
  $21:D920  0x10D920       3  -> $21:FE78   enemies of world 1, stop at column 4, row 6; world 1, stop at column 8, row 8
  $21:D929  0x10D929       3  -> $21:FEE1   enemies of 1-5
  $21:D92F  0x10D92F       3  -> $22:F44B   enemies of 1-6
  $24:9DBD  0x121DBD       3  -> $21:FDAA   enemies of 1-2
  $24:A031  0x122031       3  -> $21:FD72   enemies of 1-1
  $25:BEDE  0x12BEDE       3  -> $21:FDE2   enemies of 1-3
  $25:C1FB  0x12C1FB       3  -> $21:FEE1   enemies of 1-5
  $26:8E9C  0x130E9C       3  -> $21:FE83   enemies of world 1, fortress
  $26:B8D9  0x1338D9       3  -> $21:FEAF   enemies of the airship of world 1
  $28:8024  0x140024       3  -> $61:993C   object $0C: routine that starts it
  $28:8240  0x140240       3  -> $61:99A8   object $0C: routine of every frame
```

### Values

Numbers of the game that are new.

```
  $00:8B75  0x000B75      15                sound: where the songs of the levels lie
  $00:8BA4  0x000BA4      15                sound: where the songs of the levels lie, after a pause
  $00:FFDC  0x007FDC       4                checksum and its complement, reckoned anew
  $07:FFBA  0x03FFBA       1  $1B           sound program: first number that is no song
```

### Tables and code

Rewritten where they lie.

```
  $29:E02E  0x14E02E      40  door or pipe: takes the addresses of the next room, each with its own bank
                               25 bytes only moved within it
  $3B:8EFC  0x1D8EFC   3,794  sound program: noises, packed anew for 3-13, 3-2B, 0-06, 0-22, 0-24 (port-code) (3,702 of them changed)
                               3,407 bytes only moved within it
  $3B:F1C9  0x1DF1C9      70  sound program: noises, packed anew for 3-13, 3-2B, 0-06, 0-22, 0-24 (port-code) (69 of them changed)
                               57 bytes taken from the game, most of them from $3B:9ABA
```

### Freespace

New code and data where the game has nothing.

```
  $21:FD72  0x10FD72      56  enemies of 1-1
                               46 bytes taken from $27:EAD7
  $21:FDAA  0x10FDAA      56  enemies of 1-2
                               49 bytes taken from $27:EC5A
  $21:FDE2  0x10FDE2      53  enemies of 1-3
                               46 bytes taken from $27:E89E
  $21:FE17  0x10FE17      38  enemies of world 1, start
                               34 bytes taken from $27:F195
  $21:FE3D  0x10FE3D      59  enemies of 1-4
                               55 bytes taken from $27:F1E3
  $21:FE78  0x10FE78      11  enemies of world 1, stop at column 4, row 6; world 1, stop at column 8, row 8
  $21:FE83  0x10FE83      44  enemies of world 1, fortress
                               37 bytes taken from $27:F8DB
  $21:FEAF  0x10FEAF      50  enemies of the airship of world 1
                               46 bytes taken from $27:FC97
  $21:FEE1  0x10FEE1      44  enemies of 1-5
                               40 bytes taken from $27:EEDB
  $22:F44B  0x11744B      41  enemies of 1-6
                               37 bytes taken from $27:F1BD
  $22:F474  0x117474      12  code for the hijack at $29:C0F9
  $22:F480  0x117480      11  code for the hijack at $29:E1F9
  $3B:FFF5  0x1DFFF5      11  mark: where the copy of the game's own noises lies
  $50:8000  0x280000  15,041  songs of the levels
                               13,358 bytes taken from $0C:8002
  $60:8000  0x300000      48  SMASSPC1, list of what is taken in banks $60-$7D: owner, file offset, size
  $60:A000  0x302000     720  SMASBLK2, contents of blocks: what each marked block lets out, and the code for it
                               work RAM $7F:FEE2-FEE5, $7F:FF10-FF39
  $60:FC15  0x307C15      51  SMASSCN1, room behind the scenery: addresses and code
  $61:8000  0x308000   4,343  SMASNOI1, copy of the game's own noises, made while patching, so that the editor can bring them back
                               4,335 bytes taken from $3B:8CE0
  $61:9100  0x309100  22,915  SMASSKL2, bubbles, rainbows and sneakers: code, pictures, settings
                               work RAM $7E:E000-E41F
```

## All-Stars (USA)

- **Made for:** Super Mario All-Stars (USA), 2,097,152 bytes, CRC32 925637C7
- **Result:** 4,194,304 bytes, CRC32 92ECAC01
- **Addresses:** $bank:address in LoROM, then the offset in the file without the header of old copiers
- **Written by:** Rommm’s Game Editor
- **In short:** 23 hijacks, 19 pointers, 3,996 bytes of the game changed, 43,098 bytes added, 18,083 of them taken from other places of the game
- **Complete:** every changed byte is part of a line below

### Hijacks

Code of the game that now leads into new code.

```
  $20:8F09  0x100F09       4  JSL $61:9168  every picture while a door opens or closes
  $20:8F19  0x100F19       4  JSL $61:9201  a door has closed, before the picture fades
  $20:8F45  0x100F45       4  JSL $61:9168  every frame of play, once the pictures of all objects are made
  $20:9A72  0x101A72       6  JSL $61:92A6  a room begins and names its song
  $20:F7E8  0x1077E8       6  JSL $61:9DB1  behind a transfer that play asks for by itself, such as the letters of the pause
  $23:C08A  0x11C08A       4  JSL $61:9380  the player is drawn
  $23:C49C  0x11C49C       6  JSL $61:92F0  the player gets his colours
  $23:D17E  0x11D17E       6  JSL $61:935D  the camera asks whether it may leave the ground
  $23:D648  0x11D648       6  JSL $60:A080  a block is hit: what it does
  $23:DA2E  0x11DA2E       4  JSL $61:9254  a slope under the player's feet
  $27:9086  0x139086       5  JSL $60:A230  every frame, behind the last object
  $27:9115  0x139115       4  JSL $61:93B7  every object, before it acts
  $27:A4DF  0x13A4DF       5  JSL $61:9268  a hit that nothing protects the player from
  $27:B2BB  0x13B2BB       4  JSL $61:921D  the button that throws, ahead of the ball of fire
  $28:89BC  0x1409BC       4  JSL $60:A150  a block lets its object out
  $28:89F7  0x1409F7       5  JSL $60:A1A0  the object of a block gets its height
  $28:912F  0x14112F       4  JSL $61:9B6C  what comes out of a wood block
  $28:940F  0x14140F      20  JSL $60:FC23  the room behind the scenery: addresses of its data
  $29:9B3B  0x149B3B       5  JSL $60:A160  the enemy list is read on, sideways
  $29:9E32  0x149E32       5  JSL $60:A180  the enemy list is read on, upwards
  $29:C0F9  0x14C0F9       5  JSL $22:F474  the airship is entered: bank of its enemy list
  $29:E1F9  0x14E1F9       5  JSL $22:F480  pipe into the goal area of a world: bank of its enemy list
  $29:EB42  0x14EB42       4  JSL $60:A2B0  a room takes in its enemy list
```

### Pointers

Addresses that now name another place.

```
  $21:D7F5  0x10D7F5       3  -> $21:FEAF   enemies of the airship of world 1
  $21:D8F3  0x10D8F3       3  -> $21:FD72   enemies of 1-1
  $21:D8F9  0x10D8F9       3  -> $21:FDAA   enemies of 1-2
  $21:D8FC  0x10D8FC       3  -> $21:FDE2   enemies of 1-3
  $21:D902  0x10D902       3  -> $21:FE17   enemies of world 1, start
  $21:D90B  0x10D90B       3  -> $21:FE3D   enemies of 1-4
  $21:D911  0x10D911       3  -> $21:FE78   enemies of world 1, stop at column 4, row 6; world 1, stop at column 8, row 8
  $21:D914  0x10D914       3  -> $21:FE83   enemies of world 1, fortress
  $21:D920  0x10D920       3  -> $21:FE78   enemies of world 1, stop at column 4, row 6; world 1, stop at column 8, row 8
  $21:D929  0x10D929       3  -> $21:FEE1   enemies of 1-5
  $21:D92F  0x10D92F       3  -> $22:F44B   enemies of 1-6
  $24:9DBD  0x121DBD       3  -> $21:FDAA   enemies of 1-2
  $24:A031  0x122031       3  -> $21:FD72   enemies of 1-1
  $25:BEDE  0x12BEDE       3  -> $21:FDE2   enemies of 1-3
  $25:C1FB  0x12C1FB       3  -> $21:FEE1   enemies of 1-5
  $26:8E9C  0x130E9C       3  -> $21:FE83   enemies of world 1, fortress
  $26:B8D9  0x1338D9       3  -> $21:FEAF   enemies of the airship of world 1
  $28:8024  0x140024       3  -> $61:993C   object $0C: routine that starts it
  $28:8240  0x140240       3  -> $61:99A8   object $0C: routine of every frame
```

### Values

Numbers of the game that are new.

```
  $00:8B37  0x000B37      15                sound: where the songs of the levels lie
  $00:8B53  0x000B53      15                sound: where the songs of the levels lie, after a pause
  $00:FFD7  0x007FD7       1  $0C           size of the cartridge: 2 to this power in kilobytes
  $00:FFDC  0x007FDC       4                checksum and its complement, reckoned anew
  $07:FFBA  0x03FFBA       1  $1B           sound program: first number that is no song
```

### Tables and code

Rewritten where they lie.

```
  $29:E02E  0x14E02E      40  door or pipe: takes the addresses of the next room, each with its own bank
                               25 bytes only moved within it
  $3B:8EFC  0x1D8EFC   3,794  sound program: noises, packed anew for 3-13, 3-2B, 0-06, 0-22, 0-24 (port-code) (3,702 of them changed)
                               3,407 bytes only moved within it
  $3B:F1C9  0x1DF1C9      70  sound program: noises, packed anew for 3-13, 3-2B, 0-06, 0-22, 0-24 (port-code) (69 of them changed)
                               57 bytes taken from the game, most of them from $3B:9ABA
```

### Freespace

New code and data where the game has nothing.

```
  $21:FD72  0x10FD72      56  enemies of 1-1
                               46 bytes taken from $27:EAD7
  $21:FDAA  0x10FDAA      56  enemies of 1-2
                               49 bytes taken from $27:EC5A
  $21:FDE2  0x10FDE2      53  enemies of 1-3
                               46 bytes taken from $27:E89E
  $21:FE17  0x10FE17      38  enemies of world 1, start
                               34 bytes taken from $27:F195
  $21:FE3D  0x10FE3D      59  enemies of 1-4
                               55 bytes taken from $27:F1E3
  $21:FE78  0x10FE78      11  enemies of world 1, stop at column 4, row 6; world 1, stop at column 8, row 8
  $21:FE83  0x10FE83      44  enemies of world 1, fortress
                               37 bytes taken from $27:F8DB
  $21:FEAF  0x10FEAF      50  enemies of the airship of world 1
                               46 bytes taken from $27:FC97
  $21:FEE1  0x10FEE1      44  enemies of 1-5
                               40 bytes taken from $27:EEDB
  $22:F44B  0x11744B      41  enemies of 1-6
                               37 bytes taken from $27:F1BD
  $22:F474  0x117474      12  code for the hijack at $29:C0F9
  $22:F480  0x117480      11  code for the hijack at $29:E1F9
  $3B:FFF5  0x1DFFF5      11  mark: where the copy of the game's own noises lies
  $50:8000  0x280000  15,041  songs of the levels
                               13,358 bytes taken from $0C:8002
  $60:8000  0x300000      48  SMASSPC1, list of what is taken in banks $60-$7D: owner, file offset, size
  $60:A000  0x302000     720  SMASBLK2, contents of blocks: what each marked block lets out, and the code for it
                               work RAM $7F:FEE2-FEE5, $7F:FF10-FF39
  $60:FC15  0x307C15      51  SMASSCN1, room behind the scenery: addresses and code
  $61:8000  0x308000   4,343  SMASNOI1, copy of the game's own noises, made while patching, so that the editor can bring them back
                               4,335 bytes taken from $3B:8CE0
  $61:9100  0x309100  22,915  SMASSKL2, bubbles, rainbows and sneakers: code, pictures, settings
                               work RAM $7E:E000-E41F
```

