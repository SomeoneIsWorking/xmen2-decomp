# Packed animations (Enbaya)

libIGSg's decoder behind `igEnbayaAnimationSource`, one per playing animation.

| address | what |
| --- | --- |
| `1006e300` | `poses(track, time, &earlier, &later)`, `ret 0x10`: the two poses around `time`, after moving the decoder there |
| `1006dff0` | moves the decoder to a time: starts over where the time is nearer the start than the time last asked for, then steps forward or back |
| `1006dde0` | `step(tracks, seconds, time, forward)`: every track's other pose is this one plus `seconds` of velocity, its rotation made unit |
| `1006e460`, `1006e5e0` | read one step's changes of velocity, forward and backward |
| `1006e380`, `1006df00` | read the first pose, and set the tracks from it |

The decoder: `+0` the step, `+4` and `+8` the times of the later and earlier
pose, `+c` the animation (`+4` tracks, `+8` precision, `+c` length), `+10` the
tracks when they are on the heap, `+24` seconds per step, `+48`/`+60` the
streams of changes and of which tracks they are for, `+a9` which pose is the
later one, `+ab` whether the tracks are on the heap, `+b0` the tracks when not.

A track is `0x60` bytes: two poses of a quaternion, a position and a time, then
seven velocities at `+40` and a mask of those the stream changes at `+5c`.

A change is two bits (0, +1, -1, or look on), then four (small numbers), then a
byte, a short and a word, each its own stream, each telling the reader to look
on in the next with a zero.
