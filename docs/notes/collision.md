# Collision: the swept trace against a mesh

`XMen2.exe`, addresses at the preferred base. Read from the disassembly; the sphere path is held to
the original bodies bit for bit by the port's `collision.sweep_verify` (8.4 million triangles of one
fight).

`Sweep_TraceMesh` `0x005fd0f0` (thiscall `trace(mesh, query)`, ret 8, AL = anything hit) is reached
through the vtable slot at `0x006a3d3c`. Its frame holds the sweep state (`0x1bc` bytes):

1. It picks one of four shape objects by `query+0x30`, installing its vtable on first use
   (`0x00a0a7c0`..`0x00a0a7cc`, ready bits in `0x00a0a7d0`): 1 the sphere (leaf `0x005fd1e0`),
   2 `0x005fe8f0`, 3 `0x005ffb50`, 4 `0x005ffdf0`.
2. `Sweep_Begin` `0x00600340` fills the state from the query.
3. `Sweep_WalkNode` `0x00600020` walks the box tree and hands each leaf's triangles to the shape.

| Mesh | |
|---|---|
| `+0x00` | node count; node `i` has children `2i+1` and `2i+2` |
| `+0x04` | triangle count; a node's range is halved, the larger half to the low child |
| `+0x08` | nodes, `0x20` bytes: min, surface bits refused, max, surface bits required |
| `+0x0c` | triangles, `0x30` bytes: corners at `+0x00`, `+0x10`, `+0x20`, surface bits at `+0x1c` |

| Query | |
|---|---|
| `+0x04`, `+0x10` | start and end |
| `+0x28`, `+0x2c` | surface bits a node or triangle must have, and must not |
| `+0x34`, `+0x35` | count triangles met from behind, and from the front |

| State | |
|---|---|
| `+0x00`, `+0x04`, `+0x08` | query, mesh, shape object |
| `+0x0c`, `+0x18`, `+0x24` | swept box min and max, radius |
| `+0x64` | mesh space to the space where the sphere is a unit sphere at the origin |
| `+0x158`, `+0x164`, `+0x168`, `+0x16c` | the triangle's motion there, its length, inverse length and direction |
| `+0x178` | done: nothing nearer can be found |
| `+0x17c` | the swept box alone decides a node |
| `+0x180`, `+0x1a4` | slab test origin and inverse direction |

`Sweep_MissesBox` `0x00600160` returns nonzero for a node to skip. `SweepSphere_Triangles`
`0x005fd1e0` transforms each triangle's corners and calls `SweepSphere_TestTriangle` `0x005fd7e0`,
which tests side, plane distance, three corners, three edges and the face, and answers with the
fraction of the sweep. For a hit the loop calls the query's own handler (its vtable's first slot),
and where that accepts it, shortens the sweep in the state.
