# Particles

`libIGGfx.dll`. An `igParticleArray` keeps one `0x90` byte record a particle,
and brings a sprite's vertex array up to date from them on every frame.

| address | what |
| --- | --- |
| `1001c9d0` | `setNonConstantParticle(own time, limit)`, `ret 8`: every live particle's position, and its colour, size and turn where the format's number for each is above `limit` |
| `1001c960` | a particle's own time, and whether it is alive then |
| `1001f030` | `igPointSpriteExt::drawSprites(count, first)`, `ret 8`: six corners a particle, then the context's draw (slot `+11c`, 3 = triangle list) |

A record: position, velocity, acceleration (three floats each), colour and its
two changes (four each, from `+24`), size and its two changes (two each, from
`+54`), the turn at `+7c` (with time squared, with time, constant), then the
rate its age counts at (`+88`) and its age (`+8c`). Everything moves as
`start + velocity t + acceleration t^2`.

The array: `+8` format, `+14`/`+18` first and last time alive, `+1c` time,
`+20` stride, `+24` records, `+28` vertex array, `+30` sprite, `+34` first,
`+38` count, `+50` flags (1 its life starts over, 2 the times bound it), `+58`
live ones. The sprite borrows the vertex array (`+18`) for the call.

The game's sprite is the DirectX subclass, whose position and colour accessors
(`10040d30`, `10040d50`, `10040d70`) go to `igPointSpriteExt`'s unless the
vertex array has point sizes (`+14` bit `10`). A sprite's size space (`+24`) is
1 when its size is in the window. The vertex array's data (`+8`) holds sizes
`+3c` (halved), positions `+40`, turns `+4c`, vertices `+50`.
