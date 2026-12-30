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

Each limit is a number in its instruction: two bytes where it is compared (`cmp ax, imm16`), one signed byte where it is
shown (`push imm8`), so up to 127 fits in place.

The pool is only used through its vtable (`006884a8`: `004831f0` whether a handle is one in use, `00483270` gives an item
back, `00483250` an item's address, `00483390` a new one's handle, 0 when none is left) and made only by `00483610`
(`0x3c60` bytes). Behind the vtable: items of `0x34` bytes, constructed when taken (`004834d0`), the count in use at
`+3854`, handles at `+3858`, the mask and shift of a handle's index at `+3c58` and `+3c5c`. `0047c990` reads through a null
pointer when no item is left, so the original stops there.

An item in a save (`00481610`, read by `00482b40`) is five bytes, its kind, `+2c`, `+2d`, the hero it is for (`+2f`, `ff`
none) and where it is (`+2e`: 2 carried, 5 stored), then three lists of its effects, each a count and six bytes an effect.
The effects come from a pool of the same form (`0045fb00`, vtable `00686598`): 375 of `0x14` bytes, the count in use at
`+239c`. When none is left the item is without the effect.

The stash's list box takes one of the 128 text records all list boxes share (`menus.md`) for each piece, so a stash of
more than that could not be listed.

A save has room for `0x2fc00` bytes and drops what does not fit without a word (`004688f0`). An early save uses `0x25300`;
a piece is 4 bytes and three lists of a few bytes more.
