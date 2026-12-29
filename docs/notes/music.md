# Music streams

`XMen2.exe`. Music is played from `Sounds/eng/<x>/<y>/<name>_a.zss` (calm) and
`_c.zss` (combat) through eight stream slots, each filled 32 KB of PCM at a
time from a looping DirectSound buffer's play position.

| address | what |
| --- | --- |
| `00596050` | `MusicStream_Open`: takes a slot, makes its one or two buffers and fills them the first time |
| `00595d60` | `MusicStream_Fill(slot)`: reads the next piece for each buffer and copies it in |
| `00595b20` | `MusicFile_Read(out, bytes)`, `esi` the open file: decodes IMA ADPCM (or copies PCM) |
| `005959a0` | the room left in a slot's buffers, the smaller of the two |
| `00595930` | `MusicStream_SetVolume(slot, volume, pan)` |
| `005962f0` | `MusicStream_Play(slot)` |
| `00616770` | the IMA ADPCM decoder for one channel |
| `00616880` | the same for two, low half of each byte left |
| `008156f0` | `g_MusicFiles`: 32 open files of `28` bytes |
| `00815c18` | the eight slots of `50` bytes |

An open file: `+0` handle, `+4` length in bytes, `+8` rate (short), `+a` bits,
`+b` channels, `+c` offset in the file, `+10` position, `+14` bit 0 = ADPCM,
`+18` the decoder's two predictors, `+20` its two step indices.

A slot: `+4` buffer bytes, `+c` write position, `+1c` plays left, `+20` the
open file, `+38` the buffers, eight bytes each, `+4c` how many there are.

## Two tracks in one file

Bit `20` of a sample's flags (the third byte of its 24-byte ZSND record; `02` is
stereo) means two stereo tracks. The file holds 8192 frames of one, then 8192
of the other, and the slot has two buffers that play together. Every campaign
level's combat music is made this way; calm, town and menu music is not.

The pieces were encoded as one ADPCM stream, so the decoder arrives at each
piece from the other track's last sample and takes up to nine or so frames of
largest steps to reach the new track. That is a click in every track at every
piece, about three times a second, in the shipped files.

## Stopping every sound

`SoundManager_FadeOutAndStopAll(seconds)` (`0x0058fc70`, vtable `0x0069d1ac` +0x80) lowers the effects and music volumes
in steps over `seconds`, sets them to zero, stops everything (+0x78, `0x00591ef0`) and puts the volumes back. After each
step it runs `SoundManager_TickFor160ms` (`0x0058fdf0`), which calls the manager's tick (+0x2c, `0x0058f9a0`) in a loop
until 0.16 s have passed (`0x0069d260`). The frame stands still for as long. Opening Options goes through it twice; every
movie change and level load through it at least once.
