# Shadow Field Card

All angles in degrees. `sin`/`cos`/`tan` take degrees.
`tan(x) = sin(x) / cos(x)`.

Bearing is where the shadow points, clockwise from true north:

`0=N`, `+90=E`, `-90=W`, `180=S`.

To find north: `north_turn = -bearing`; positive = clockwise.

## Quick rule

- Sun above `5°`: use the main bearing.
- At noon: use the noon block.
- Sunrise swing: use the standard formula first 2 h; use `k = hours/10` for 1–4 h.

| method | use when | worst error |
|---|---|---|
| main bearing | sun > `5°` | about `4°` |
| sunrise swing, standard | first `2 h` | `<1°` at 1 h; `3.5°` at 2 h |
| sunrise swing, `k = hours/10` | `1–4 h` | `0.2°` at 1 h; `1.3°` at 2 h; `4.6°` at 3 h; `11.8°` at 4 h |
| sunrise direction | at the horizon | `≤2°` with the `2°` row |
| noon | at noon | length exact; direction by sign |

## 1. Limits

- At the geographic pole, north is undefined and there is no unique shortest shadow.
- Polar day: use the main bearing if the sun is above `5°`. Polar night: no shadow.
- Near overhead, a small declination error swings the bearing a lot.

## 2. Inputs

| name | meaning |
|---|---|
| `time` | current time |
| `noon` | time of the shortest shadow |
| `sunrise` | actual sunrise time |
| `latitude` | `+` north, `−` south |
| `declination` | solar declination; `+` north, `−` south |
| `stick_height` | height of the vertical stick |

Use one clock for `time`, `noon`, and `sunrise`.

### Declination

```text
equinox_angle = + days from nearest equinox   between Mar and Sep
                − days from nearest equinox   between Sep and Mar

declination = 23.45 * sin(equinox_angle)
```

This is within about `±1°`; use an almanac for 1° work. Near an equinox, declination changes about `0.4°` per day. At a solstice, the nearest equinox is about `92` days away.

## 3. Noon

At `time = noon`, compare `latitude` and `declination`:

```text
bearing = 0      if latitude > declination    (shadow north)
bearing = 180    if latitude < declination    (shadow south)
```

If `latitude = declination`, the shadow has zero length and no direction.

```text
noon_zenith_angle = abs(latitude − declination)
noon_shadow_length = stick_height * tan(noon_zenith_angle)
```

- `noon_zenith_angle < 90°`: finite shadow.
- `= 90°`: the sun grazes the horizon; shadow effectively infinite.
- `> 90°`: the sun is below the horizon at noon; no shadow.

## 4. Main bearing

```text
hours_from_noon = abs(time − noon)
angle_from_noon = 15 * hours_from_noon

east_west_part = sin(angle_from_noon)

north_part = sin(latitude) * cos(angle_from_noon)
             − cos(latitude) * tan(declination)

angle_from_meridian = 90 * east_west_part
                      / (east_west_part + abs(north_part))

angle_from_north = angle_from_meridian          if north_part ≥ 0
                 = 180 − angle_from_meridian    if north_part < 0

morning_sign = −1   if time < noon
             = +1   if time ≥ noon

bearing = morning_sign * angle_from_north
```

`north_part > 0` means the shadow points north; `< 0` means south. `angle_from_meridian` is a hand approximation; the worst bearing error is about `4°`.

If `angle_from_noon = 0` and `north_part = 0`, use the noon block: the shadow is zero.

## 5. Sunrise

### 5.1 Sunrise time

```text
sunrise_factor = tan(latitude) * tan(declination)
sunrise_angle = arcsin(sunrise_factor)

day_half_length = (90 + sunrise_angle) / 15
sunrise = noon − day_half_length
sunset  = noon + day_half_length
```

Easy version:

```text
day_half_length ≈ 6 + 4 * sunrise_factor
```

Use the easy version below `55°`; use the exact `arcsin` version above `55°` or near polar day. At `60°` the easy version is about `15 min` off.

- `abs(sunrise_factor) > 1`: no sunrise or sunset (polar day or night).
- `abs(sunrise_factor) = 1`: the sun grazes the horizon.

At the geographic pole, `tan(latitude)` is undefined: no sunrise or sunset, and no unique noon. Refraction makes the visible sunrise a few minutes earlier; ignore it for shadow direction.

### 5.2 Sunrise direction

`sunrise_offset` is the angle of the sunrise shadow away from west. Positive = south of west; negative = north of west.

```text
simple = declination
medium = declination / cos(latitude)
exact  = arcsin( sin(declination) / cos(latitude) )

sunrise_bearing = −(90 + sunrise_offset)
```

For a `2°` target:

| use `simple` | use `medium` | otherwise |
|---|---|---|
| `abs(latitude) ≤ 22°` | `abs(latitude) ≤ 51°` | `exact` |

```text
if abs(latitude) + abs(declination) > 90:  no sunrise
elif abs(latitude) ≤ 22:                  sunrise_offset = declination
elif abs(latitude) ≤ 51:                  sunrise_offset = declination / cos(latitude)
else:                                     sunrise_offset = arcsin( sin(declination) / cos(latitude) )
```

At `abs(latitude) + abs(declination) = 90°`, the sun grazes the horizon. At the horizon the shadow length is effectively infinite; this block gives direction only.

High latitude (`|latitude| ≥ 57°`):

```text
r = declination / (90° − |latitude|)

if |r| ≤ 0.55:
    offset = 60 * r
else:
    offset = sign(r) * (90 − 85 * sqrt(1 − |r|))

sunrise_bearing = −(90 + offset)
```

- `|latitude| + |declination| ≤ 90°`.
- `|r| ≤ 1`; if `|r| > 1`, no sunrise; at `= 1`, the sun grazes.
- Pole undefined.

Max `|declination|` for `|r| ≤ 0.55`:

| `|latitude|` | max `|declination|` |
|---:|---:|
| 57° | 18.15° |
| 60° | 16.50° |
| 63° | 14.85° |
| 66° | 13.20° |
| 70° | 11.00° |
| 75° | 8.25° |
| 80° | 5.50° |
| 85° | 2.75° |
| 89° | 0.55° |

### 5.3 Sunrise swing — up to 4 hours

**Standard (best first 2 h):**
```text
hours_from_sunrise = time − sunrise
turn = 15 * sin(latitude) * hours_from_sunrise
bearing = sunrise_bearing + turn
```

**Better 1–4 h (`k = hours/10`):**
```text
hours_from_sunrise = time − sunrise
k = hours_from_sunrise / 10
turn = 15 * sin(latitude - k*declination) * hours_from_sunrise
bearing = sunrise_bearing + turn
```

Use in the morning, sun above `5°`, before noon. Standard is best first 2 h; `k=h/10` is good 1–4 h. Stop at 4 h. `turn` is signed: positive clockwise, negative counterclockwise.

Errors: standard `<1°` at 1 h, about `3–4°` at 2 h; `k=h/10` about `0.2°` at 1 h, `1.3°` at 2 h, `4.6°` at 3 h, `11.8°` at 4 h.

### 5.4 Clock noon and EoT

```text
mean_noon = 12:00 + 4 min/° × (standard_meridian − longitude)
B = 360 × (N − 83) / 364
EoT = 9.87 sin(2B) − 7.53 cos(B) − 1.5 sin(B)   minutes
clock_noon = mean_noon − EoT
```

`N` = day of year. `longitude`: `+` east, `−` west. `standard_meridian = 15 × UTC offset`.
Positive `EoT` means the sundial is ahead; subtract it. Add `1 h` if daylight saving is active.

**83 analysis** — worst `|EoT error|`, `N = 1..365`:

| EoT | phase `c` | max |
|---|---:|---:|
| 2-term | 81 | 2.68 min |
| 2-term | 83 | 1.77 min |
| 3-term | 81 | 1.16 min |
| 3-term | 83 | 0.61 min |

`c = 82.58` is the 3-term max optimum: `0.48 min`. Singapore, 1 Dec (`N = 335`): 3-term `c = 83` ≈ `10.618 min`; actual ≈ `10.709 min`; error ≈ `0.09 min`.

## 6. Hand trig

```text
sin(x) ≈ x / 60             0° ≤ x ≤ 33°
cos(x) ≈ 1 − (x / 85)²      0° ≤ x ≤ 57°

sin(90° − x) = cos(x)
cos(90° − x) = sin(x)
```

Worst error is about `1.1°` of angle.

| angle from noon | hours from noon | `sin` | `cos` |
|---:|---:|---:|---:|
| 0° | 0 | 0 | 1.000 |
| 15° | 1 | .259 | .966 |
| 30° | 2 | .500 | .866 |
| 45° | 3 | .707 | .707 |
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

## 7. Distance from angles

```text
1° latitude  ≈ 111 km
1° longitude ≈ 111 * cos(latitude) km

km north/south = Δlatitude * 111
km east/west   = Δlongitude * 111 * cos(latitude)
```

At 40°: 1° longitude ≈ 85 km.
At 60°: 1° longitude ≈ 55.5 km.

## 8. City latitude examples — 2° level

- **simple**: Mumbai `19.1°N`, Mexico City `19.4°N`
- **medium**: São Paulo `23.5°S`, Dhaka `23.8°N`, Delhi `28.6°N`, Cairo `30.0°N`, Shanghai `31.2°N`, Tokyo `35.7°N`, Beijing `39.9°N`
- **exact**: London `51.5°N`, Berlin `52.5°N`, Moscow `55.8°N`, Stockholm `59.3°N`, Reykjavik `64.1°N`, Punta Arenas `53.2°S`, Ushuaia `54.8°S`

## 9. Extras — noon derivation

At noon, `angle_from_noon = 0`, so `cos(angle_from_noon) = 1`:

```text
north_part = sin(latitude) − cos(latitude) * tan(declination)
           = sin(latitude) − cos(latitude) * (sin(declination) / cos(declination))
           = (sin(latitude) * cos(declination)
              − cos(latitude) * sin(declination)) / cos(declination)
           = sin(latitude − declination) / cos(declination)
```

Because `cos(declination) > 0`, the sign is just the sign of `sin(latitude − declination)`. The noon direction depends only on `latitude − declination`; the noon length is `stick_height * tan(abs(latitude − declination))`.

**If in doubt:** use the main bearing with the sun above `5°`.
