# What the game remembers of a map

`XMen2.exe`. Read from code, not measured. The owner hangs at `+3b0` of the map manager (`00484990`).

| address | what |
| --- | --- |
| `00465d80` | (name) a map's record: its index, or -1 |
| `00466960` | (name) records the map being left; with five records and none for it, the one with the lowest time goes |
| `004664d0` | (record, name, flags, time) fills a record from the map as it is |
| `00465ec0` | (record, free) empties a record; `free` also gives back the items it holds (`00479c10`) |
| `00465f90` | empties all: a new game (`004843b2`), before a load (`00487492`) |
| `00466020` | (index left out, or -1) packs the name table, dropping names no record uses |
| `00484170` | (name) whether a map has a record |
| `00485e40` | entering a map: looks its record up and puts it back (`004667e0`, `00465650`, `00465630`) |
| `00484a60`, `00484b70` | write and read all of it in a save |

The owner: five records of `55e0` bytes, their count at `+1ad64`, `26c` bytes more at `+1ad68`, the time at `+1afd8`.

A record:

| offset | what |
| --- | --- |
| `+0` | the map's name, a handle in the name table (`006021a0`, `0x800` names, low 24 bits the index) |
| `+4` | up to `0x300` entries of `18` bytes: two names (`+0`, `+4`), kind and state bytes, an item when bit 0 of `+11` is set |
| `+4808` | how many |
| `+480c` | `0x100` shorts: the entry of each numbered entity |
| `+4a0c`.. | entries of entities without a number (300 at most), then their count at `+4c6c` |
| `+4c70`.. | entries of the things the scripts left (`004b76f0`), then their count at `+5274` |
| `+5278` | what is unexplored, `34c` bytes, as `Fog_Get` has it |
| `+55c4` | five numbers of `004583f0` |
| `+55d8` | the time it was made |

The stream a save is written to and read from is `2fc00` bytes with the place in it, a pointer, behind them (`004688f0`,
`00468940`). A name is put in the table by `0041a3c0` (table, text, bytes with the zero, 1).
