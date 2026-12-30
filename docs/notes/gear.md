# Gear carried and stored

`XMen2.exe`. The items' owner is `Money_Get` (`00480a00`, vtable `00688314`), read from code, not measured.

| address | what |
| --- | --- |
| `0047c130` | slot `+4c(kind)`: how many the party carries, 20 at most |
| `0047c1c0` | slot `+50()`: how many are in the stash (items whose slot `+18` is 5), 60 at most |
| `0047c990` | slot `+e4(out)`: a new item from the pool, null when it is empty |
| `0047c4c0`, `0047f7a0` | slots `+8`, `+c`: write and read all of it in a save |
| `00483610` | the pool of item objects, 256 (`00483170`) |

Both limits are only compared with at these places: `0047a5dc` and `005e0022` (taking one up), `005a9676` (into the
stash), `005a9ef5` and `005a9f45` (`005a9f45` with kind 4), and shown by `005d3348`, `005d3382`, `005e195f`.

In a save the items are a count and then each item in turn, carried and stored in one list, followed by the items lying
in the level, again a count and up to 150 of them. Reading makes one pool item for each and skips an item's bytes when
the pool is empty, which would put the rest of the read out of step.
