# Shadow Field Card

All angles in degrees. `sin`/`cos` take degrees.
All times use the same clock. `noon` is the time of the shortest shadow.

**Bearing is where the shadow points**, clockwise from true north:

```text
        N  0
        |
W −90 --+-- +90 E
        |
        S ±180
```

To find north: sight from the stick base along the shadow to its tip, then turn by:

```text
north_turn = −bearing
```

Positive `north_turn` = clockwise. Example: bearing `−40°` (40° west of north) → turn `+40°` clockwise.

---

## 0. Limits and accuracy

**Default:** one master bearing formula for the whole day, anchored to `noon`.

- Use the master only when the sun is more than about `5°` above the horizon.
- Near sunrise/sunset the shadow is long and sensitive. For the first `2 h` after sunrise, use the horizon block.
- Sunrise is not a fixed clock time. Use the actual `sunrise` for your date and place.
- No `|latitude| + |declination| ≤ 90°` condition is needed for the master. The horizon block does need it.
- Polar night: no shadow. At the geographic pole, north is undefined and there is no unique shortest shadow.
- At noon when `latitude = declination`: zero-length shadow; direction undefined.
- There is no fixed daylight window. Check the sun altitude.

| method | use when | worst error |
|---|---|---|
| **master bearing** | any time, sun > `5°` | `4.1°` |
| **horizon swing** | first `2 h` after sunrise | `<1°` at `1 h`; `3.5°` at `2 h` |
| **sunrise direction** | at the horizon | `≤2°` with the `2°` row |
| **noon direction / length** | at noon (shortest shadow) | geometric; see caveats |

---

## 1. Inputs

| symbol | meaning |
|---|---|
| `time` | current time, on any consistent clock |
| `noon` | time of the shortest shadow, on the same clock |
| `sunrise` | actual sunrise time, on the same clock |
| `latitude` | `+` north, `−` south |
| `declination` | solar declination; `+` north, `−` south |
| `stick_height` | height of the vertical stick |

Use one clock for `time`, `noon`, and `sunrise`. If you use clock time, set `noon` to the clock time of the shortest shadow and `sunrise` to the clock time of sunrise. No conversion to a fixed clock noon is needed.

All methods assume a vertical stick on level ground. Shadow direction does not depend on stick height; length scales with it.

### Declination

```text
equinox_angle = + (days from nearest equinox)   between Mar equinox and Sep equinox
                − (days from nearest equinox)   between Sep equinox and Mar equinox

declination = 23.45 * sin(equinox_angle)
```

- At an equinox: `equinox_angle = 0`
- At a solstice: `equinox_angle = ±90`
- `equinox_angle` advances about `1°` per day.
- `declination` changes about `0.4°` per day near an equinox, and almost not at all near a solstice.

Near overhead (`abs(latitude − declination)` small), a small declination error can swing the bearing a lot. Near the horizon it matters much less.

---

## 2. Master bearing — anchored to noon

```text
hours_from_noon = abs(time − noon)
angle_from_noon = 15 * hours_from_noon

side_part = sin(angle_from_noon)

north_part = sin(latitude) * cos(angle_from_noon)
             − cos(latitude) * tan(declination)

meridian_angle = 90 * side_part
                 / (side_part + abs(north_part))

angle_from_north = meridian_angle          if north_part ≥ 0
                 = 180 − meridian_angle    if north_part < 0

morning = time < noon
east_west_sign = −1   if morning       (west)
               = +1   if not morning   (east)

bearing = east_west_sign * angle_from_north
```

**Reading it:**

- `hours_from_noon` is measured from the **shortest shadow**, not from a clock noon.
- `side_part` is the sideways size: `0` at noon, `1` at the horizon.
- `north_part` is the exact scaled north part. Positive means the shadow points north; negative means south. It changes through the day.
- `meridian_angle` is the angle from the nearest north/south line, `0–90°`.
- `angle_from_north` is the unsigned angle from north, `0–180°`.
- `east_west_sign` puts the shadow west in the morning and east in the afternoon.

At noon this automatically gives the shortest-shadow direction. No separate noon bearing formula is needed.

### 2.1 Noon — shortest shadow

At `time = noon`:

```text
hours_from_noon = 0
angle_from_noon = 0
side_part = 0
north_part = sin(latitude) − cos(latitude) * tan(declination)
```

```text
bearing = 0        if north_part > 0    (shadow north)
bearing = ±180     if north_part < 0    (shadow south)
```

If `north_part = 0`, the shadow has zero length; direction is undefined.

Shortest shadow length:

```text
noon_zenith_angle = abs(latitude − declination)
noon_shadow_ratio = tan(noon_zenith_angle)
noon_shadow_length = stick_height * noon_shadow_ratio
```

- `noon_zenith_angle < 90°`: finite shadow.
- `noon_zenith_angle = 90°`: sun on the horizon; shadow effectively infinite.
- `noon_zenith_angle > 90°`: sun below the horizon at noon; no shadow.
- At the geographic pole the sun's altitude is constant; there is no unique shortest shadow.

This is **geometric**. Refraction, the finite solar disk, a tilted stick, or a sloping ground can change the exact noon length. Near the zenith, refraction can make an otherwise zero shadow finite.

### 2.2 Near noon — no second formula

The old near-noon shortcut used `sin(latitude − declination)` and `sin(angle_from_noon)`. It omitted both the `cos(angle_from_noon)` correction and the `/cos(declination)` scale. At `latitude = 30°, declination = +23.45°, 2 h before noon`, the master is about `2.7°` off; the old shortcut is about `10.2°` off. Use the master.

---

## 3. Horizon — first 2 hours after sunrise

Use this block only near the horizon. The master is weakest there, so this block is anchored to the actual sunrise.

### 3.1 Sunrise time

```text
sunrise_factor = tan(latitude) * tan(declination)

sunrise_angle = arcsin(sunrise_factor)       # signed, degrees

exact: day_half_length = (90 + sunrise_angle) / 15
easy:  day_half_length ≈ 6 + 4 * sunrise_factor

sunrise = noon − day_half_length
sunset  = noon + day_half_length
```

- `noon`, `sunrise`, and `sunset` are on the same clock.
- The `6 h` is the equinox half-day, not 6 a.m.
- `sunrise_factor > 1` or `< −1`: no sunrise/sunset that day (polar day or polar night).
- `abs(sunrise_factor) = 1`: the sun grazes the horizon.

The easy version is within a few minutes below `55°`, about `15–20 min` at `60°`, about `22 min` at `62°`, about `50 min` at `65°`, and hours near polar day. Use the exact `arcsin` version above `55°` or near polar day.

Refraction makes the visible sunrise a few minutes earlier at low latitude; the correction grows near the poles. Ignore it for shadow direction.

### 3.2 Sunrise direction — 3 levels

`sunrise_offset` is the angle of the sunrise shadow away from west.

- Positive = shadow **south** of west.
- Negative = shadow **north** of west.

```text
simple = declination
medium = declination / cos(latitude)
exact  = arcsin( sin(declination) / cos(latitude) )

sunrise_bearing = −(90 + sunrise_offset)
```

For a `2°` target:

| use `simple = declination` | use `medium = declination / cos(latitude)` | otherwise |
|---|---|---|
| `abs(latitude) ≤ 22°` | `abs(latitude) ≤ 51°` | `exact` |

```text
if |latitude| + |declination| > 90:  no sunrise (polar day or night)
elif |latitude| ≤ 22:                sunrise_offset = declination
elif |latitude| ≤ 51:                sunrise_offset = declination / cos(latitude)
else:                                sunrise_offset = arcsin( sin(declination) / cos(latitude) )
```

For `1°` use `simple` up to `15°` and `medium` up to `44°`. For `5°` use `simple` up to `33°` and `medium` up to `58°`.

At smaller declination the errors are smaller; the thresholds are conservative. At exactly `90°` the sun grazes the horizon.

At the horizon the shadow length is effectively infinite; this block gives direction only. Sunrise is not a fixed clock time, so use the actual `sunrise`.

### 3.3 First 2 hours — sunrise swing

Use this when you know the time since sunrise, morning only, with the sun above `5°`.

```text
hours_from_sunrise = time − sunrise

turn = 15 * sin(latitude) * hours_from_sunrise

bearing = sunrise_bearing + turn
```

`turn` is signed:

- positive turns the bearing clockwise
- negative turns it counterclockwise

Optional angle from west:

```text
angle_from_west = sunrise_offset − turn
```

**Accuracy:** `1 h` after sunrise under `1°`; `2 h` about `3–4°`. At `3 h` the master is better on average, especially at low latitude; do not stretch the swing further.

The swing errors assume `sunrise` and `sunrise_bearing` are exact. The easy sunrise time can add several degrees, and near polar day it can exceed `20°`; use the exact time above `55°`.

The exact horizon block uses two `arcsin` calls: one for the time, one for the direction. If you want only one, use the easy `4×` time below `55°` and the 3-level direction; above `55°` use exact and accept two calls.

**Low-latitude warning:** near the equator, `sin(latitude) ≈ 0`, so this formula predicts almost no swing while the real shadow still moves. Switch to the master after about `1 h` there.

---

## 4. Hand trig

Use when you have no calculator. `x` is in degrees, `0° ≤ x ≤ 90°`.

```text
sin(x) = x / 60                          0° ≤ x ≤ 33°
sin(x) = 1 − ((90 − x) / 85)²            33° < x ≤ 90°

cos(x) = 1 − (x / 85)²                   0° ≤ x ≤ 57°
cos(x) = (90 − x) / 60                   57° < x ≤ 90°
```

The pieces meet at the split. Worst error is about `1.1°` of angle, or `0.013` in sine/cosine value.

### Common values

| angle from noon | hours from noon | `sin` | `cos` |
|---:|---:|---:|---:|
| 0° | 0 | 0 | 1.000 |
| 15° | 1 | .259 | .966 |
| 30° | 2 | .500 | .866 |
| 33° | — | .545 | .839 |
| 45° | 3 | .707 | .707 |
| 57° | — | .839 | .545 |
| 60° | 4 | .866 | .500 |
| 75° | 5 | .966 | .259 |
| 90° | 6 | 1.000 | 0 |

For angles outside `0°–90°`:

```text
sin(180° − x) = sin(x)
sin(−x) = −sin(x)
cos(180° − x) = −cos(x)
cos(−x) = cos(x)
```

---

## Appendix — city latitude examples (2° level)

At the `2°` sunrise-offset target:

- **simple** (`abs(latitude) ≤ 22°`): Mumbai `19.1°N`, Mexico City `19.4°N`.
- **medium** (`abs(latitude) ≤ 51°`): São Paulo `23.5°S`, Delhi `28.6°N`, Cairo `30.0°N`, Shanghai `31.2°N`, Tokyo `35.7°N`, Beijing `39.9°N`.
- **exact** (above `51°`): London `51.5°N`, Berlin `52.5°N`, Moscow `55.8°N`, Stockholm `59.3°N`, Reykjavik `64.1°N`, Punta Arenas `53.2°S`, Ushuaia `54.8°S`.

---

**If in doubt:** use the master bearing with the sun above `5°`. Near the horizon, use the horizon block for the first `2 h`. `noon` is the shortest shadow; `sunrise` is actual.
