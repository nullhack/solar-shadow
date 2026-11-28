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

Positive `north_turn` = turn clockwise.

| bearing | meaning | turn to north |
|---:|---|---:|
| `−40°` | 40° west of north | `+40°` clockwise |
| `+40°` | 40° east of north | `−40°` counterclockwise |
| `±180°` | south | `180°` |

---

## Quick start

- **Default:** use the **all-day bearing**. It works from 6:00 to 18:00 and needs no sunrise time.
- **Shortest shadow:** use the **noon block**.
- **Within 3 hours of sunrise:** use the **sunrise swing**.
- **Last 2 hours before noon:** use the **noon special case** — the all-day formula with one term dropped.

### At a glance

| You need | Use | Time window | Worst error |
|---|---|---|---|
| Shadow bearing, any time | All-day | 6:00–18:00 | `7.5°`; `4.1°` with `/cos(declination)` |
| Shadow bearing, near noon | Noon special case | 10:00–12:00 | `~10°` at 10:00; `~6°` at 11:00; exact at noon |
| Shadow bearing, near sunrise | Sunrise swing | first 3 h after sunrise | `<1°` at 1 h; `3–4°` at 2 h; `≤9°` at 3 h |
| Sunrise shadow direction | 3-level offset | at the horizon | `≤2°` with the 2° rule |
| Sunrise time | `4×` estimator | — | a few minutes below 55°; `~20 min` at 60° |
| Shortest shadow | Noon block | solar noon | exact given `latitude`, `declination` |

Worst errors assume `|latitude| ≤ 89°`, `|declination| ≤ 23.45°`, and the sun above `5°`, unless stated.

---

## 1. Conventions

| Symbol | Meaning |
|---|---|
| `latitude` | `+` north, `−` south |
| `declination` | solar declination; `+` north, `−` south |
| `solar_hour` | local solar time; `12 = noon` |
| `bearing` | shadow direction clockwise from north |
| `stick_height` | height of the vertical stick |

All methods assume a **vertical stick on level ground**. Shadow direction does not depend on stick height; shadow length scales with it.

If you only have clock time, calibrate noon from the shortest shadow:

```text
solar_hour = clock_hour + (12 − clock_noon)
```

where `clock_noon` is the clock time of the shortest shadow.

---

## 2. Declination

```text
equinox_angle = + (days from nearest equinox)   between Mar equinox and Sep equinox
                − (days from nearest equinox)   between Sep equinox and Mar equinox

declination = 23.45 * sin(equinox_angle)
```

- At an equinox: `equinox_angle = 0`
- At a solstice: `equinox_angle = ±90`
- One day is about `1°`

This is the input approximation; its error is small compared with the bearing errors below.

---

## 3. Common solar-hour values

| `solar_hour` | `hours_from_noon` | `angle_from_noon` | `sin` | `cos` |
|---:|---:|---:|---:|---:|
| 6:00 or 18:00 | ±6 | 90° | 1.000 | 0 |
| 7:00 or 17:00 | ±5 | 75° | .966 | .259 |
| 8:00 or 16:00 | ±4 | 60° | .866 | .500 |
| 9:00 or 15:00 | ±3 | 45° | .707 | .707 |
| 10:00 or 14:00 | ±2 | 30° | .500 | .866 |
| 11:00 or 13:00 | ±1 | 15° | .259 | .966 |
| 12:00 | 0 | 0° | 0 | 1.000 |

```text
hours_from_noon = 12 − solar_hour
angle_from_noon = 15 * abs(hours_from_noon)
```

---

## 4. Shortest shadow

The shortest shadow occurs at solar noon and lies on the meridian.

```text
noon_angle = abs(latitude − declination)

noon_shadow_ratio = sin(noon_angle) / cos(noon_angle)

noon_shadow_length = stick_height * noon_shadow_ratio
```

`noon_angle` is the angle of the noon sun from vertical.

Direction:

- `latitude > declination` → noon shadow points **north**
- `latitude < declination` → noon shadow points **south**
- `latitude = declination` → zero-length shadow; direction undefined

Edge cases:

- `noon_angle < 90°` → finite shadow
- `noon_angle = 90°` → sun on the horizon; shadow effectively infinite
- `noon_angle > 90°` → sun below the horizon at noon; no noon shadow

**Error:** exact given `latitude` and `declination`; no bearing approximation. Only those inputs affect it.

---

## 5. Bearing — all-day (general)

This is the master formula. It covers 6:00–18:00.

```text
hours_from_noon = 12 − solar_hour
angle_from_noon = 15 * abs(hours_from_noon)

side_part = sin(angle_from_noon)

north_part = sin(latitude − declination)
             − sin(latitude) * (1 − cos(angle_from_noon))

meridian_angle = 90 * side_part
                 / (side_part + abs(north_part))

angle_from_north = meridian_angle          if north_part ≥ 0
angle_from_north = 180 − meridian_angle    if north_part < 0

east_west_sign = −1   for 6:00–12:00   (west)
               = +1   for 12:00–18:00  (east)

bearing = east_west_sign * angle_from_north
```

### Reading it

- `side_part` is the sideways component: `1` at 6:00/18:00, `0` at noon.
- `north_part` is the north/south component. It starts as `sin(latitude − declination)` at noon and grows toward morning/evening.
- `meridian_angle` is the angle from the nearest north/south line, `0–90°`.
- `angle_from_north` is the unsigned angle from north, `0–180°`.
- If `north_part < 0`, the shadow points south, so the angle is measured from the south end.
- `east_west_sign` places the shadow west in the morning and east in the afternoon.

At noon this reduces to the shortest-shadow direction.

### Error

```text
simple version:          max ~7.5°, p95 ~4.9°, mean ~2.5°
with /cos(declination):  max ~4.1°, p95 ~4.1°, mean ~2.5°
```

At 9:00 or 15:00: max `~4.1°`, mean `~2°`.

Optional accuracy bump — divide the first term by `cos(declination)`:

```text
north_part = sin(latitude − declination) / cos(declination)
             − sin(latitude) * (1 − cos(angle_from_noon))
```

---

### 5a. Near-noon special case — 10:00 to 12:00

This is the all-day formula with the correction term dropped.

```text
hours_from_noon = 12 − solar_hour
angle_from_noon = 15 * hours_from_noon

side_part = sin(angle_from_noon)
noon_north = sin(latitude − declination)

meridian_angle = 90 * side_part
                 / (side_part + abs(noon_north))

bearing = −meridian_angle          if latitude ≥ declination
bearing = −180 + meridian_angle    if latitude < declination
```

At noon `side_part = 0`, so `meridian_angle = 0`.

The dropped term is:

```text
− sin(latitude) * (1 − cos(angle_from_noon))
```

It is `0` at noon, about `0.034 * sin(latitude)` at 11:00, and about `0.134 * sin(latitude)` at 10:00.

### Error

- Exact at noon.
- 11:00–12:00: worst about `6°`.
- 10:00: worst about `10°` at mid-latitude; near the equator it is usually `1–2°`.
- If you need 10:00 at mid-latitude, use the all-day formula.

---

## 6. Sunrise time and direction

### 6a. Sunrise time

```text
sunrise_factor = (sin(latitude) * sin(declination))
               / (cos(latitude) * cos(declination))

exact: sunrise_hour = 6 − arcsin(sunrise_factor) / 15
easy:  sunrise_hour ≈ 6 − 4 * sunrise_factor
```

- `sunrise_hour` is solar time.
- `|sunrise_factor| > 1` → no sunrise/sunset that day (polar day or polar night).
- `|sunrise_factor| = 1` → sun grazes the horizon.

**Error of the easy version:** a few minutes below 55°, about `20 min` at 60°, worse near polar day. Use the exact `arcsin` version above 55° or near polar day.

For clock time:

```text
clock_sunrise = clock_noon − (12 − sunrise_hour)
```

Refraction makes the visible sunrise about 4 minutes earlier; ignore it for shadow direction.

---

### 6b. Sunrise shadow direction — 3 levels

`sunrise_offset` is the angle of the sunrise shadow away from west.

- Positive = shadow **south** of west
- Negative = shadow **north** of west

```text
simple = declination
medium = declination / cos(latitude)
exact  = arcsin( sin(declination) / cos(latitude) )

sunrise_bearing = −(90 + sunrise_offset)
```

Worst error at solstice:

| target error | use `simple = declination` | use `medium = declination / cos(latitude)` | otherwise |
|---:|---:|---:|---|
| `1°` | `abs(latitude) ≤ 15°` | `abs(latitude) ≤ 44°` | `exact` |
| `2°` | `abs(latitude) ≤ 22°` | `abs(latitude) ≤ 51°` | `exact` |
| `5°` | `abs(latitude) ≤ 33°` | `abs(latitude) ≤ 58°` | `exact` |

Use the **2° row** for shadow work.

```text
if |latitude| + |declination| > 90:  no sunrise (polar day or night)
elif |latitude| ≤ 22:                sunrise_offset = declination
elif |latitude| ≤ 51:                sunrise_offset = declination / cos(latitude)
else:                                sunrise_offset = arcsin( sin(declination) / cos(latitude) )
```

At smaller declination the errors are smaller; the thresholds are conservative. At exactly `90°` the sun grazes the horizon.

**Important:** this is the shadow direction at the **horizon**, not at 6:00 solar. 6:00 solar is not sunrise except at the equator or equinox.

---

## 7. Near-sunrise swing — first 3 hours

Use this when you know the time since sunrise. It swings the sunrise bearing toward noon.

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

### Error

```text
1 h after sunrise:  under 1°
2 h:                about 3–4°
3 h:                up to ~9° worst (low latitude, large declination)
```

At mid-latitudes it is usually within a few degrees for the first 3 hours.

### Low-latitude warning

Near the equator, `sin(latitude) ≈ 0`, so this formula predicts almost no swing while the real shadow still moves. Switch to the all-day formula earlier there.

**Do not try to stretch this to 4–6 hours.** There is no simple correction that works across latitudes and seasons. After 3 hours, use the all-day formula; in the last 2 hours before noon, use the noon special case.

---

## 8. Extras

### 8a. Sunrise level by latitude — 2° target

| `abs(latitude)` | sunrise offset level | example cities |
|---:|---|---|
| `≤ 22°` | `simple = declination` | Mumbai 19.1°N, Mexico City 19.4°N |
| `22–51°` | `medium = declination / cos(latitude)` | São Paulo 23.5°S, Delhi 28.6°N, Cairo 30.0°N, Shanghai 31.2°N, Tokyo 35.7°N, Beijing 39.9°N |
| `> 51°` | `exact = arcsin(...)` | London 51.5°N, Berlin 52.5°N, Moscow 55.8°N, Stockholm 59.3°N, Reykjavik 64.1°N, Punta Arenas 53.2°S, Ushuaia 54.8°S |

Level is set at solstice. At smaller declination, `simple` is often enough at higher latitude.

---

### 8b. Hand sin/cos — 85/60

Use when you have no calculator. `x` is in degrees, `0° ≤ x ≤ 90°`.

```text
sin(x) = x / 60                          0° ≤ x ≤ 33°
sin(x) = 1 − ((90 − x) / 85)²            33° < x ≤ 90°

cos(x) = 1 − (x / 85)²                   0° ≤ x ≤ 57°
cos(x) = (90 − x) / 60                   57° < x ≤ 90°
```

The pieces meet at the split. Worst error is about `1.1°` of angle, or `0.013` in sine/cosine value.

### 8c. Common sin/cos values

| `x` | `sin x` | `cos x` |
|---:|---:|---:|
| 0° | 0 | 1.000 |
| 15° | .259 | .966 |
| 30° | .500 | .866 |
| 33° | .545 | .839 |
| 45° | .707 | .707 |
| 57° | .839 | .545 |
| 60° | .866 | .500 |
| 75° | .966 | .259 |
| 90° | 1.000 | 0 |

For angles outside `0°–90°`:

```text
sin(180° − x) = sin(x)
sin(−x) = −sin(x)
cos(180° − x) = −cos(x)
cos(−x) = cos(x)
```

Also: `sin(x) = cos(90° − x)`.

---

## 9. Field notes

- Use **solar time**. The shortest shadow occurs at true solar noon.
- Use only when the sun is more than about `5°` above the horizon; below that the shadow is very long and sensitive.
- **6:00 solar is not sunrise.** It equals sunrise only at the equator or equinox.
- Polar night: no shadow. At the geographic pole, north is undefined.
- At noon when `latitude = declination`: zero-length shadow; direction undefined.
- The all-day formula needs no sunrise time and no `|latitude| + |declination| ≤ 90°` condition; just require the sun above `5°`.
- The sunrise offset and sunrise time methods do need `|latitude| + |declination| ≤ 90°`; above that there is no sunrise.
- If in doubt, use the **all-day formula**.
