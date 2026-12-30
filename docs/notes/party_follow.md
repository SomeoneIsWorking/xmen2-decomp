# How the party follows

`XMen2.exe`. Each hero of the party the game plays has a mind; the leader (the hero a player holds) leaves a trail that
the others are put on when they fall behind.

| address | what |
| --- | --- |
| `005252e0` | `Minds_Get()`: the owner of the minds; its slot `+258(index)` gives one, the index being the entity's `+7dc` |
| `005125a0` | the mind's think; `+550` of the mind is the game time it ran at |
| `005045e0` | records the leader's trail, every 0.3 s, a spot whenever the leader's grid cell changes |
| `0050cf70` | the follow step; calls `00504720` for a follower who is behind and off the screen (`+47c` of the mind 0) |
| `0050a490` | `(force)`, `ret 4`: the same call, asked for by script through `00523b30` |
| `00504720` | `PartyTrail_PlaceFollower(out, 0, follower, leaderPos, keep, 0, force)`, `ret 1c`, `this` the trail, `al` whether placed |
| `00503860` | `PartyTrail_Place(spot, follower, leaderPos, keep, 0)`, `ret 14`, `al` whether placed: refuses a spot something stands on; puts the follower 24 above it with no speed, where they hang until they next move |
| slot `+150(point)` of an entity | puts it there |
| `00505760` | `PartyMind_FormationSlot(leader, follower)`, `ret 8`, by handle: the follower's number in the formation |
| `00503b90` | `PartyMind_FormationSpot(leader, out, slot)`, `ret c`: where that number stands round the leader, moved to walkable ground |
| `004952f0` | `WalkGrid_Get()`, vtable `00689c2c`: `+1c(spot, from, 0)`, `ret c`, whether the cell is blocked; `+20()` the size of a cell, 40; `+28(spot)`, `ret 4`, whether it is on the grid; `+2c(out, spot)`, `ret 8`, the middle of its cell, 5 above the floor |

A trail is `1f4` bytes, at `0078afd0` by the leader's number: 30 spots of `10` bytes from `+8` (a point, then a byte for
"in use" at `+14`), the next to write at `+1ec`, and whether it has gone round at `+1f0`.

`00504720` goes from the newest spot to the oldest and takes the first that is on the grid, no farther from the leader
than the follower is, and, unless forced, out of the camera's sight (radius 40). While the leader stands still every
near spot is in sight, so a follower with no way to walk, as at the drop in `madri5`, stays where they are until the
leader has moved on.
