# Shadow Bearing — Field Card

All angles in degrees. All `sin`/`cos` arguments are in degrees.  
Solar time: **12:00 = local solar noon**.

Bearing is the direction the shadow points, measured from true north.
It is the shadow direction, not the sun direction.

```text
 0 = N
+90 = E
−90 = W
±180 = S
```

To find north: sight from the stick base along the shadow to its tip, then turn by `−bearing`. A positive turn is clockwise.

## Legend

- `latitude` — latitude; `+` north, `−` south
- `declination` — solar declination; `+` north, `−` south
- `solar_hour` — local solar time; 12 = noon
- `hours_from_noon` — `12 − solar_hour`; negative in the afternoon
- `angle_from_noon` — `15 × abs(hours_from_noon)`; 0 at noon, 45 at 9:00 or 15:00
- `side_part` — sideways shadow component; positive; west in the morning, east in the afternoon
- `north_part` — north component of the shadow; negative means the shadow points south
- `meridian_angle` — angle from the nearest north/south line; 0–90
- `angle_from_north` — unsigned angle between the shadow and north; 0–180
- `east_west_sign` — `−1` in the morning (west), `+1` in the afternoon (east)
- `bearing` — signed shadow direction from north
- `equinox_angle` — signed days from the nearest equinox, used directly as degrees
- `stick_height` — height of the vertical stick
- `noon_angle` — angular distance of the noon sun from overhead
- `noon_shadow_ratio` — noon shadow length divided by stick height
- `noon_shadow_length` — length of the shortest shadow

## Common solar-hour values

| `solar_hour` | `angle_from_noon` | `sin` | `cos` |
|---:|---:|---:|---:|
| 6:00 or 18:00 | 90° | 1.000 | 0 |
| 7:00 or 17:00 | 75° | .966 | .259 |
| 8:00 or 16:00 | 60° | .866 | .500 |
| 9:00 or 15:00 | 45° | .707 | .707 |
| 10:00 or 14:00 | 30° | .500 | .866 |
| 11:00 or 13:00 | 15° | .259 | .966 |
| 12:00 | 0° | 0 | 1.000 |

## 1. Declination

```text
equinox_angle = + (days from nearest equinox)   between Mar equinox and Sep equinox
                − (days from nearest equinox)   between Sep equinox and Mar equinox

declination = 23.45 * sin(equinox_angle)
```

At an equinox: `equinox_angle = 0`.  
At a solstice: `equinox_angle = ±90`.  
One day is about `1°`.

## 2. Bearing — 6:00 to 18:00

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
east_west_sign = +1   for 12:00–18:00  (east)

bearing = east_west_sign * angle_from_north
```

`north_part ≥ 0` means the shadow points north.  
`north_part < 0` means it points south.

Morning shadows are west of the noon line, so the bearing is negative.  
Afternoon shadows are east of the noon line, so the bearing is positive.

This one formula covers the whole day. There is no mirror hour and no separate afternoon rule.

At noon:

```text
side_part = 0  →  meridian_angle = 0
```

- `latitude > declination` → `bearing = 0`
- `latitude < declination` → `bearing = ±180` (the same direction)
- `latitude = declination` → direction undefined

For uniform ~4° accuracy at every hour, divide the first `north_part` term by `cos(declination)`:

```text
north_part = sin(latitude − declination) / cos(declination)
             − sin(latitude) * (1 − cos(angle_from_noon))
```

### Noon / shortest shadow

The noon shadow is the shortest shadow of the day and lies on the meridian.

```text
noon_angle = |latitude − declination|

noon_shadow_ratio = sin(noon_angle) / cos(noon_angle)

noon_shadow_length = stick_height * noon_shadow_ratio
```

Direction:

- `latitude > declination` → noon shadow points north
- `latitude < declination` → noon shadow points south
- `latitude = declination` → shadow length zero; direction undefined

Requires `|latitude − declination| < 90°` for a finite noon shadow.

At exactly `90°`, the sun is on the horizon. If `|latitude − declination| > 90°`, the sun is below the horizon at noon.

## Accuracy

Morning and afternoon, 6:00–18:00, `|latitude| ≤ 89°`, `|declination| ≤ 23.45°`, sun above `5°`:

```text
simple version:          max ~7.5°, p95 ~4.9°, mean ~2.5°
with /cos(declination):  max ~4.1°, p95 ~4.1°, mean ~2.5°
```

At 9:00 or 15:00: max ~4.1°, mean ~2°.

The `90 × side_part / (side_part + |north_part|)` ratio is a vector angle approximation. It is exact at 0°, 45°, and 90°, and never off by more than about 4°.

## Field notes

- Use **solar time**. The shortest shadow occurs at true solar noon.
- Use only when the sun is more than about `5°` above the horizon.
- Polar night: no shadow. At the geographic pole, north is undefined.
- At noon when `latitude = declination`: zero-length shadow, direction undefined.
- No sunrise-time calculation is needed.
- No `|latitude| + |declination| ≤ 90°` condition is needed; just require the sun above `5°`.

## Hand sin/cos — 85/60 (complementary)

Use this when you have no calculator. `x` is the angle in degrees, `0° ≤ x ≤ 90°`.

```text
sin(x) = x / 60                          0° ≤ x ≤ 33°
sin(x) = 1 − ((90 − x) / 85)²            33° < x ≤ 90°

cos(x) = 1 − (x / 85)²                   0° ≤ x ≤ 57°
cos(x) = (90 − x) / 60                   57° < x ≤ 90°
```

The two pieces meet at the split. Worst error is about `1.1°` of angle, or `0.013` in sine/cosine value.

The rulebook's `57.3` / `1/2` version uses the exact tangent and Taylor parabola. This `85/60` version is tuned to be easier to remember and about twice as accurate.

### Sin/cos values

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
