# Shadow Field Card

All angles in degrees. `sin`/`cos` take degrees.
**Solar time:** `12:00 = local solar noon`.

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

Positive `north_turn` = clockwise.

---

## 0. Limits and accuracy

**Default:** one master bearing formula for the whole day.

- Use the master only when the sun is more than about `5°` above the horizon.
- The horizon block is the exception: it gives direction at the horizon itself.
- Near sunrise/sunset the shadow is long and sensitive. Use the horizon block for the first `2 h` after sunrise.
- `6:00 solar` is **not** sunrise. It equals sunrise only at the equator or equinox.
- No `|latitude| + |declination| ≤ 90°` condition is needed for the master. The horizon block does need it.
- Polar night: no shadow. At the geographic pole, north is undefined.
- At noon when `latitude = declination`: zero-length shadow; direction undefined.
- `6:00–18:00` is not a daylight guarantee. Check the sun altitude.

| method | use when | worst error |
|---|---|---|
| **master bearing** | any time, sun > `5°` | `4.1°` |
| **horizon swing** | first `2 h` after sunrise | `<1°` at `1 h`; `3.5°` at `2 h` |
| **sunrise direction** | at the horizon | `≤2°` with the `2°` row |
| **noon direction / length** | solar noon | geometric; direction undefined at `latitude = declination` |

---

## 1. Inputs

| symbol | meaning |
|---|---|
| `latitude` | `+` north, `−` south |
| `declination` | solar declination; `+` north, `−` south |
| `solar_hour` | local solar time; `12 = noon` |
| `stick_height` | height of the vertical stick |

Shadow direction does not depend on stick height; length scales with it.

If you only have clock time, calibrate noon from the shortest shadow:

```text
solar_hour = clock_hour + (12 − clock_noon)
```

where `clock_noon` is the clock time of the shortest shadow.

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

Near overhead — when `abs(latitude − declination)` is small — the bearing is very sensitive to declination error. Near the horizon it is less sensitive.

---

## 2. Master bearing — all day

```text
hours_from_noon = 12 − solar_hour
angle_from_noon = 15 * abs(hours_from_noon)

side_part = sin(angle_from_noon)

north_part = sin(latitude) * cos(angle_from_noon)
             − cos(latitude) * sin(declination) / cos(declination)

meridian_angle = 90 * side_part
                 / (side_part + abs(north_part))

angle_from_north = meridian_angle          if north_part ≥ 0
                 = 180 − meridian_angle    if north_part < 0

east_west_sign = −1   if solar_hour < 12   (west)
               = +1   if solar_hour ≥ 12   (east)

bearing = east_west_sign * angle_from_north
```

**Reading it:**

- `side_part` is the magnitude of the east/west component: `1` at 6:00/18:00, `0` at noon.
- `north_part` is the exact shadow north component, scaled by `cos(declination)`. Positive = shadow north; negative = shadow south.
- `meridian_angle` is a rational approximation to the angle from the nearest north/south line; the whole formula’s worst error is about `4.1°`.
- `angle_from_north` is the unsigned angle from north, `0–180°`.
- `east_west_sign` puts the shadow west in the morning and east in the afternoon.

At noon this automatically gives the shortest-shadow direction.

### 2.1 Noon — shortest shadow (special case)

At solar noon, the master already gives the direction:

```text
angle_from_noon = 0
side_part = 0
north_part = sin(latitude − declination) / cos(declination)
```

```text
bearing = 0        if north_part > 0    (shadow north)
bearing = ±180     if north_part < 0    (shadow south)
```

If `north_part = 0`, the shadow has zero length; direction is undefined.

Shortest shadow length:

```text
noon_zenith_angle = abs(latitude − declination)
noon_shadow_ratio = sin(noon_zenith_angle) / cos(noon_zenith_angle)
noon_shadow_length = stick_height * noon_shadow_ratio
```

- `noon_zenith_angle < 90°`: finite shadow.
- `noon_zenith_angle = 90°`: sun on the horizon; shadow effectively infinite.
- `noon_zenith_angle > 90°`: sun below the horizon at noon; no shadow.
- `noon_zenith_angle = 0`: zero-length shadow; direction undefined.

At the geographic pole the sun’s altitude is constant; there is no unique shortest shadow. This is geometric: refraction and the finite solar disk blur the exact noon.

### 2.2 Near noon — no second formula

The old near-noon shortcut used `sin(latitude − declination)` and `sin(angle_from_noon)`. It lacks both the `cos(angle_from_noon)` correction and the `/cos(declination)` scale.

At `latitude=30°, declination=+23.45°, 10:00`:

```text
exact master:  2.7° error
old shortcut: 10.2° error
```

Use the master. It is already short, and it does not break at `latitude = declination`.

---

## 3. Horizon — first 2 hours after sunrise

Use this block only near the horizon. The master is weakest there, so this block anchors to the exact sunrise direction.

### 3.1 Sunrise time

```text
sunrise_factor = (sin(latitude) * sin(declination))
               / (cos(latitude) * cos(declination))

exact: sunrise_hour = 6 − arcsin(sunrise_factor) / 15
easy:  sunrise_hour ≈ 6 − 4 * sunrise_factor
```

- `sunrise_hour` is solar time.
- `|sunrise_factor| > 1`: no sunrise/sunset that day (polar day or polar night).
- `|sunrise_factor| = 1`: the sun grazes the horizon.

The easy `4×` version is within a few minutes below `55°`, about `15–20 min` at `60°`, about `22 min` at `62°`, about `50 min` at `65°`, and hours near polar day. Use the exact `arcsin` version above `55°` or near polar day.

For clock time:

```text
clock_sunrise = clock_noon − (12 − sunrise_hour)
```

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

At the horizon the shadow length is effectively infinite; this block gives direction only. `6:00 solar` is not sunrise except at the equator or equinox.

### 3.3 First 2 hours — sunrise swing

Use this morning only, with the sun above `5°`.

```text
hours_after_sunrise = solar_hour − sunrise_hour

turn = 15 * sin(latitude) * hours_after_sunrise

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

The swing errors assume **exact** `sunrise_hour` and `sunrise_bearing`. Using the `4×` time near polar day can push the error past `20°`; use the exact time above `55°`.

The exact horizon block uses two `arcsin` calls: one for time, one for direction. If you want to avoid that, use the `4×` time and the 3-level direction below `55°`.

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

| angle | solar hour | `sin` | `cos` |
|---:|---|---:|---:|
| 0° | 12:00 | 0 | 1.000 |
| 15° | 11:00 or 13:00 | .259 | .966 |
| 30° | 10:00 or 14:00 | .500 | .866 |
| 33° | — | .545 | .839 |
| 45° | 9:00 or 15:00 | .707 | .707 |
| 57° | — | .839 | .545 |
| 60° | 8:00 or 16:00 | .866 | .500 |
| 75° | 7:00 or 17:00 | .966 | .259 |
| 90° | 6:00 or 18:00 | 1.000 | 0 |

For angles outside `0°–90°`:

```text
sin(180° − x) = sin(x)
sin(−x) = −sin(x)
cos(180° − x) = −cos(x)
cos(−x) = cos(x)
```

Also:

```text
sin(x) = cos(90° − x)

sin(latitude − declination) =
    sin(latitude) * cos(declination)
  − cos(latitude) * sin(declination)
```

---

## Appendix — city latitude examples (2° level)

- **simple:** Mumbai 19.1°N, Mexico City 19.4°N
- **medium:** São Paulo 23.5°S, Delhi 28.6°N, Cairo 30.0°N, Shanghai 31.2°N, Tokyo 35.7°N, Beijing 39.9°N
- **exact:** London 51.5°N, Berlin 52.5°N, Moscow 55.8°N, Stockholm 59.3°N, Reykjavik 64.1°N, Punta Arenas 53.2°S, Ushuaia 54.8°S

---

**If in doubt:** use the master bearing with the sun above `5°`. Near the horizon, use the horizon block for the first `2 h`.
