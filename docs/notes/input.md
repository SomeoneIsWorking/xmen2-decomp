# Gameplay input: from a bound action to the controller record

## The per-frame record

`CPlayerController` (`FUN_00554840`) clears its record every frame — a held
mask at `+0x2f8` and a float per slot from `+0x2fc` — and hands both to
`FUN_0061a810`, which fills them with one call to `FUN_0061a4c0` per
(slot, action):

```
cdecl float resolve(uint32_t *held, float *slots, int slot, int action,
                    const int *player, float sign)
```

`FUN_0061a4c0` asks the controller manager (`FUN_00551ed0`, vtable `+0x3c`)
for the player's binding row, reads the action's value with `FUN_00629630`
(the largest magnitude over the action's four bindings), and when
`|value| > 0.75` (the float at `0x00682c10`) sets `1 << slot` in `*held` and
stores `|value|`, times `sign` when `sign` is non-zero, into `slots[slot]`.
It returns `slots[slot]` in `ST(0)` either way.

A stick binding resolves to its positive half, `0..1`: `FUN_00627650` scales
the DirectInput axis (range `[-1000, 1000]`) by `0.001` and `FUN_006273b0`
keeps the half the binding code names. So the value is analog up to here.

Only eight calls pass a sign, and they are the axes:

| slot | actions (sign) | meaning |
|---|---|---|
| 1 | Forward (+1), Backward (−1) | movement Y |
| 0 | MoveLeft (−1), MoveRight (+1) | movement X |
| 3 | CameraUp (+1), CameraDown (−1) | camera Y |
| 2 | CameraLeft (−1), CameraRight (+1) | camera X |

Every other call (attacks, powers, triggers, potions, the d-pad actions)
passes sign 0, and for those the 0.75 is a press point.

## Why a stick steered like a key pad

The 0.75 gate is per axis. A full diagonal is 0.71 on each axis and was
dropped whole; a push at 30° kept one axis and lost the other; any push under
three quarters did nothing. Measured headless through the touch stick before
the change: 18% deflection did not move the hero, full deflection ran. The
game could be steered in eight directions only — on a real pad too.

## What the character does with the pair

The movement code treats (slot 0, slot 1) as a vector. Measured headless with
the gate removed, through the touch stick (`X2_VIRTUAL_PAD=1`,
`--no-window --d3d8 --control`, `/touch` drags):

- It starts walking at a length of about 0.3, in any direction: 0.283 along
  one axis stays still, 0.326 walks; a diagonal of length 0.40 (0.284 per
  axis) walks. That minimum is radial and it is the game's own.
- Speed grows with length. In 0.6 s the camera, which follows the hero, moved
  about 60 px at 0.40, about 106 px at 0.67 and 120–160 px at 1.0.

So the Xbox-style analog walk/run was there all along; the PC resolver's
per-axis gate was the only thing in the way.

## The port's answer

`src/native/stick_axis_override.cpp` overrides `FUN_0061a4c0` for the eight
signed calls only: any non-zero value is stored, with the retail side effects
(held bit, signed store, `ST(0)` return, `EAX` = `slots`). The sign-0 calls run
the retail body unchanged.

The dead zone the 0.75 used to supply moves to where both components of a
stick are known: the pad sample (`dinput_pad_sample.cpp`) applies a radial dead
zone with XInput's recommended radii (`pad_stick_dead_zone.h`) and rescales
past it. The synthetic pad that the touch stick drives is exempt, because the
touch stick has its own dead zone (`src/input/thumb_stick.cpp`).

The touch stick also starts its travel at the game's walk minimum
(`ThumbStick::kWalkStart`, 0.33): past its own small dead zone the first bit
of travel is the slowest walk, so the whole ring steers instead of its inner
third doing nothing.

## Physical codes, and the two triggers

`FUN_00627650` resolves a pad binding's code. `0x01..0x14` go through
`FUN_006273b0`: the signed halves of the `DIJOYSTATE2` axes, then the POV's four
directions. `0x15..0x31` are the bytes of the button array at state `+0x30`,
read as 1.0 or 0.0; the ten buttons of a 360 pad use `0x15..0x1e`.

DirectInput reports a 360 pad's triggers as the two ends of one axis, codes
`0x05` (left) and `0x06` (right). Held together they cancel, and either one
alone counts only past the 0.75 press point above. The Xbox release reads them
as two buttons.

## The menus read the working bank

Menus take Accept and Back from rows 4 and 5 (LowAttack, HighAttack) of the
working bank, controllers 4..7, as a fight does. Putting another pad code on
those rows of the working bank swaps Accept and Back in the pause menus, with
the menu bank (12..15) unchanged.

## The Use button in play

`FUN_0042dbf0` fills a command: a mask of the buttons held, then one of those
pressed. Bits: 4 attack, 5 smash, 6 jump, 7 powers (right trigger), 8 use and
guard (X).

- `0x004fce50(handler; hero, command)` picks the move the pressed buttons chain
  to from the hero's own move (`hero + 0x378`). `FUN_00427c80(hero; action)`
  returns that chained move or 0 (1 attack, 3 guard, 0x1a fallback);
  `FUN_00427ca0(hero; name handle *)` finds a move by name;
  `FUN_0042c340(hero; move, 1)` starts one.
- Idle and running chain "guard" to `guarddecide` (`Data/shared_nodes.XMLB`),
  handler `ch_guard_decide`, start `0x004ec090`. It uses the target at
  `hero + 0x774`; without one it looks 48 units ahead and starts `grabstart` (heroes
  with the Grab skill), `pickupobjectstart`, or `grabfallback` for an enemy the
  hero cannot grab; otherwise nothing. The moves of a combination chain guard to
  nothing.
- `hero + 0x3d4` is the player's number, bit 2 of `hero + 0x3d8` is set in flight.
