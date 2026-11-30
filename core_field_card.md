# Core Field Card — Noon + Sunrise/Sunset Swing

Bearing is where the shadow points, clockwise from true north:

```text
0 = N      +90 = E      -90 = W      ±180 = S
```

## Inputs

Use one clock for `time`, `noon`, `sunrise`, and `sunset`.

| name | meaning |
|---|---|
| `time` | current time |
| `noon` | time of the shortest shadow |
| `sunrise` | actual sunrise time |
| `sunset` | actual sunset time |
| `latitude` | `+` north, `−` south |
| `declination` | solar declination; `+` north, `−` south |
| `stick_height` | height of the vertical stick |

**Clock noon.** If `noon` is not known:

```text
clock_noon ≈ 12:00 + 4 min/° × (standard_meridian − longitude)
```

`longitude`: `+` east, `−` west. `standard_meridian = 15 × UTC offset`. Worst error about `±15 min` from the equation of time. Add `1 h` for daylight saving.

## Equations to remember

1. **Declination.** `declination = 23.45 * sin(equinox_angle)`. `equinox_angle` is signed days from the nearest equinox: `+` between Mar and Sep, `−` between Sep and Mar. Accurate about `±1°`.

2. **Hand sin/cos.** `sin x ≈ x / 60` (`0–33°`); `cos x ≈ 1 − (x / 85)²` (`0–57°`); `sin(90 − x) = cos x`; `tan = sin / cos`.

3. **Distance.** `1° latitude ≈ 111 km`; `1° longitude ≈ 111 * cos(latitude) km`.

4. **Noon direction.** `latitude > declination -> 0 N`; `latitude < declination -> 180 S`; `latitude = declination -> zero shadow`.

5. **Noon length.** `stick_height * tan(abs(latitude − declination))`.

6. **Sunrise time.** Easy: `sunrise = noon − 6 h − 240 * tan(latitude) * tan(declination) min`. Exact fallback: `day_half = (90 + arcsin(tan(latitude) * tan(declination))) / 15`. Easy error about `4–5 min` at `55°` and `15 min` at `60°`; use exact above `55°` or in polar conditions.

7. **Sunrise bearing.** `sunrise_bearing = -(90 + declination / cos(latitude))`.

   ```text
   simple = declination                     abs(latitude) ≤ 22°
   medium = declination / cos(latitude)     abs(latitude) ≤ 51°
   exact  = arcsin(sin(declination) / cos(latitude))
   ```

   `2°` target: simple up to `22°`, medium up to `51°`, exact otherwise. At `60°`, medium is about `6°` off.

8. **Sunrise/sunset swing.** `k = hours / 10`; `turn = 15 * sin(latitude − k * declination) * hours`. Morning: `bearing = sunrise_bearing + turn`. Afternoon: `bearing = sunset_bearing − turn`.

## Noon

At `time = noon`, compare `latitude` and `declination`:

```text
latitude > declination  ->  bearing 0    (shadow north)
latitude < declination  ->  bearing 180  (shadow south)
latitude = declination  ->  zero-length shadow; no direction
```

```text
noon_gap = abs(latitude − declination)
noon_shadow_length = stick_height * tan(noon_gap)
```

## Sunrise time

```text
sunrise_factor = tan(latitude) * tan(declination)
day_half = (90 + arcsin(sunrise_factor)) / 15
sunrise = noon − day_half
```

Easy, below about `55°` latitude:

```text
sunrise = noon − 6 h − 240 * sunrise_factor min
```

## Sunrise bearing

`sunrise_offset` is measured from west:

- positive: shadow south of west
- negative: shadow north of west

```text
sunrise_bearing = -(90 + sunrise_offset)
```

## Sunrise/sunset swing

```text
hours = time − sunrise          morning
hours = sunset − time           afternoon
k = hours / 10
turn = 15 * sin(latitude − k * declination) * hours
```

Morning: `bearing = sunrise_bearing + turn`.
Afternoon: `bearing = sunset_bearing − turn`.

```text
sunset = noon + day_half
sunset_bearing = -sunrise_bearing
```

`turn` is signed: positive clockwise, negative counterclockwise.

## Limits

- Bearing work: sun above `5°`.
- Noon: `noon_gap < 90` finite; `noon_gap = 90` sun grazes the horizon, shadow effectively infinite; `noon_gap > 90` sun below the horizon, no shadow.
- Noon at the geographic pole: no unique shortest shadow, so `noon` is undefined.
- `latitude = declination`: zero-length shadow, no direction.
- Sunrise/sunset: `abs(tan(latitude) * tan(declination)) > 1` none that day (polar day or night); `= 1` the sun grazes the horizon.
- Sunrise bearing: requires `abs(latitude) + abs(declination) ≤ 90°`; `= 90°` the sun grazes the horizon; `> 90°` no sunrise. Medium is within about `2°` to `51°` and about `6°` off at `60°`.
- Horizon shadows are effectively infinite; sunrise/sunset bearings give direction only.
- Swing: use `1–4 h` from sunrise or sunset; stop at `4 h`. Errors about `0.2°` at `1 h`, `1.3°` at `2 h`, `4.6°` at `3 h`, `11.8°` at `4 h`.
- Declination: within about `±1°`; use an almanac for `1°` work. Near an equinox it changes about `0.4°/day`.
- Refraction makes visible sunrise a few minutes earlier; ignore it for shadow direction.
- Scope: noon and the `1–4 h` horizon swing.

All angles in this card are in degrees.
