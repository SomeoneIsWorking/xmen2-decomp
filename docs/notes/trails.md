# Trails

`XMen2.exe`. A trail keeps the last positions of what it follows and draws a
ribbon through them on every frame, turned to face the camera.

| address | what |
| --- | --- |
| `0040c0e0` | `FxTrail_Draw(writer, time, matrix)`, `ret c`, `this` is the trail's second base at `+104`: the whole ribbon |
| `0040c080` | `FxTrail_Fade(i, count, progress)`, `ret c`, a float: `i / count + 0.5 - progress` held to 0..1, or 1 with flag `10` |
| `0040be80` | `FxTimed_Progress(time)`, `ret 4`, slot `+f4` of the object: `(time - start) / duration` |
| `00404570` | `FxTrail_Axes(matrix, out)`, `ret 8`, slot `+f8`: the matrix's third, first and second columns |
| `00583fc0` | `VertexWriter_Begin(primitive)`, slot `+4` of the writer |
| `00584120` | `VertexWriter_AddTextured(position, uv, colour, swapped)`, `ret 10`, slot `+10`; swapped stores `(1 - v, u)` |
| `00584600` | `VertexWriter_End()`, slot `+14`: draws a list of three or more |

Offsets from the object (vtable `00680b2c`; the base at `+104` has `00680b20`):
`+24` duration, `+28` start, `+90`, `+a4`, `+b8`, `+cc` the colour's four parts,
`+fc` flags (`10` no fade, `100` colour multiplied by its alpha, `40000` the
texture lies across), `+10c` half width, `+134` repeats, `+148` points in use
(a short), `+14a` the newest (a short), `+14c` length one repeat covers, `+150`
24 points, `+270` 24 lengths, one a point. Colour, width and repeats are each
`a t^2 + b t + c` of the progress, three floats; the last two are followed by
their most and least.

The points are a ring; the oldest is `newest - count + 1`. The sides of the
ribbon are the camera's axis crossed with each segment. The first and last
points take one pair of vertices each and are clear. Every segment between is
four pairs, at 0, 1/4, 1/2 and 3/4 of the Catmull-Rom curve through its two
points and their neighbours, except the last segment, which is one pair at its
start. After that pair the texture's position is set to the repeats alone, not
to the distance.

The writer: `+c` room, `+14` first vertex, `+20` vertices added, `+24` texture
coordinate sets, `+28`, `+2c`, `+30` where the next position, colour and texture
coordinate go, and for each its array and stride: `+44`/`+48`, `+60`/`+64`,
`+7c`/`+80`. It drops a vertex when `first + added + 1 >= room`.
