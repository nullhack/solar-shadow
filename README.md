# Solar Shadow

Rules and a simulator for the shadow direction of a vertical pole, given latitude, solar declination, and true solar time.

The main reference is [`shadow-north-rulebook.md`](shadow-north-rulebook.md). It covers the exact bearing formula, noon and sunrise/sunset limits, worked examples, hand sin/cos approximations, and a compact field rule of thumb.

## Quick morning card

`rot` is the shadow angle from north toward west: north 0°, west 90°, south 180°.
`L` is signed latitude (+N), `d` is signed declination (+N), and all times are true solar time.

### 6:00–9:00 — sunrise rule

```text
sunrise_tilt  = arcsin( sin(d) / cos(L) )
sunrise_angle = 90 + sunrise_tilt

u = hours after sunrise
rot = sunrise_angle - 15 * sin(L) * u
```

Sunrise time, if needed:

```text
H0 = arccos( -tan(L) * tan(d) )
sunrise = 12 - H0 / 15
```

Use only while the sun is up.

### 9:00–12:00 — noon rule

```text
h = 15 * (12 - solar_time)

tan(rot) = tan(h) / sin(L - d)
```

Time shortcuts:

```text
9am    1.00 / sin(L - d)
10am   0.58 / sin(L - d)
11am   0.27 / sin(L - d)
```

Take the inverse tangent. If the right side is negative, add 180°.

At noon: `rot = 0` if `L > d`, `rot = 180` if `d > L`, and the direction is undefined if `L = d` (zero-length shadow).

## Accuracy

Worst error over `L = 0…60°`, `d = ±23.45°`, sun up:

```text
Sunrise rule:  7am <2°,  8am <4°,  9am <8°
Noon rule:     9am <10°, 10am <7°, 11am <4°, noon exact
```

At 9am either rule is acceptable; the field split switches to the noon rule.

## Simulator

Open `shadow_simulator.ipynb` with JupyterLab or VS Code. The notebook dependencies are declared in `pyproject.toml`.

## Polar check

There is no sunrise or sunset if `|L| + |d| > 90°` (polar day or polar night).
