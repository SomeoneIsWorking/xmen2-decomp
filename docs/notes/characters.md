# The character table

One object, `g_characterTable`, made on first use with `0x12334` bytes. Offsets are from its start.

| Offset | What |
| --- | --- |
| `+0x4` | 31 records of `0x4f8` bytes: the 21 heroes and the characters of the level |
| `+0x9aa4` | the records' handles, `count << shift \| index`; mask at `+0x9b20`, shift at `+0x9b24` |
| `+0x9b28` | names, `0x1c` bytes each, by id: text, record's handle at `+0x10`, level `+0x14`, flags `+0x18` (1 hero, 2 unlocked, 4 playable, 8 wanted in the level, 0x10 just read) |
| `+0xbba8` | the number of names, from 1; `0x129` is the most, and the game's two lists use them all |
| `+0xbbac` | the index of names by text, for `0x129` too |
| `+0xd588` | two sets of 22 copies, `0x160` bytes each, by id: what the lists gave the heroes, and a second set |
| `+0x11218` | 22 skill blocks of `0x44` bytes for heroes; `+0x11864` 11 of `0x88` for others |
| `+0x11e84` | the unlocked ids, shorts, their number at `+0x120d8` |
| `+0x120dc` | the heroes' ids in the order of the list, their number at `+0x12330` |

`CharacterTable_Fill` reads `data/herostat` and `data/npcstat` with `CharacterTable_Parse`: a name gets the next id, a
hero also a record. `CharacterTable_Empty` frees them. All code that uses a name's address lies between
`CharacterTable_ClearUnlocked` and `CharacterTable_CodeEnd`.

Outside it two tables are as long as the list of heroes: the places by id (`HeroPlaces_Written`, `HeroPlaces_Read`), and
the names in the team menu, 21 of `0x14` bytes at `0x008b1010`, sorted by `TeamMenu_ListHeroes`.

A save is a block of `0x2fc00` bytes with the place of the next byte behind it. `Game_WriteSave` fills it from the start
and ends with `[SAVEGAMEEND`; what follows is never read. `CharacterTable_WriteSave` writes the heroes by id without a
name, then the unlocked ids and the second set of copies.
