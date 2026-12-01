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
mean_noon = 12:00 + 4 min/° × (standard_meridian − longitude)
B = 360 × (N − 83) / 364
EoT ≈ 10 sin(2B) − 7 cos(B)   minutes
clock_noon = mean_noon − EoT
```

`N` = day of year (`1` = 1 Jan). `longitude`: `+` east, `−` west. `standard_meridian = 15 × UTC offset`. Error max ≈`1.8 min`, mean ≈`1.05 min`. Add `1 h` for daylight saving.

## Equations to remember

1. **Declination.** `declination = 23.45 * sin(equinox_angle)`. `equinox_angle` is signed days from the nearest equinox (Mar 20 / Sep 22): `+` between Mar and Sep, `−` between Sep and Mar. Accurate about `±1°`.

2. **Hand sin/cos.** `sin x ≈ x / 60` (`0–33°`); `cos x ≈ 1 − (x / 85)²` (`0–57°`); `sin(90 − x) = cos x`; `tan = sin / cos`.

3. **Distance.** `1° latitude ≈ 111 km`; `1° longitude ≈ 111 * cos(latitude) km`.

4. **Noon direction.** `latitude > declination -> 0 N`; `latitude < declination -> 180 S`; `latitude = declination -> zero shadow`.

5. **Noon length.** `stick_height * tan(abs(latitude − declination))` (`abs(latitude − declination) < 90°`).

6. **Sunrise time.** Easy (<55°): `sunrise = noon − 6 h − 240 * tan(latitude) * tan(declination) min`. Worst-case error about `4–5 min` at `55°` and `15 min` at `60°`.

7. **Sunrise bearing.** `sunrise_bearing = -(90 + declination / cos(latitude))` (`abs(latitude) ≤ 51°`).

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

Easy, below `55°` latitude (worst-case errors):

```text
sunrise = noon − 6 h − 240 * sunrise_factor min
sunset = noon + 6 h + 240 * sunrise_factor min
```

Worst-case error is about `4–5 min` at `55°` and about `15 min` at `60°`. Use exact above `55°` or in polar conditions.

## Sunrise bearing

`sunrise_offset` is measured from west:

- positive: shadow south of west
- negative: shadow north of west

```text
sunrise_bearing = -(90 + sunrise_offset)
```


| method | `sunrise_offset` | use when | error |
|---|---|---|---|
| simple | `declination` | `abs(latitude) ≤ 22°` | about `2°` |
| medium | `declination / cos(latitude)` | `22° < abs(latitude) ≤ 51°` | about `2°` to 51°; `6°` at 60° |
| exact | `arcsin(sin(declination) / cos(latitude))` | `51° < abs(latitude) < 57°` | exact |

`2°` target: simple up to `22°`, medium `22–51°`, exact `51–57°`.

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

For `|r| ≤ 0.55`:

```text
|declination| ≤ 49.5° − 0.55 × |latitude|
```

Hand error is about `2.7°` at `57°`, falling to about `2°` above `66°`. Use exact for `51–57°`; use this hand form for `≥57°`.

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

With easy sunrise, use the easy `sunset` in Sunrise time.

`turn` is signed: positive clockwise, negative counterclockwise.

## Limits

- Bearing work: sun above `5°`.
- Noon: `noon_gap < 90` finite; `noon_gap = 90` sun grazes the horizon, shadow effectively infinite; `noon_gap > 90` sun below the horizon, no shadow.
- Geographic pole: `tan(latitude)` is undefined and north is undefined, so `noon`, sunrise, sunset, and bearings are undefined.
- `latitude = declination`: zero-length shadow, no direction. Noon direction is unreliable if `abs(latitude − declination) < ~1°`: declination error can flip it.
- Sunrise/sunset: `abs(tan(latitude) * tan(declination)) > 1` none that day (polar day or night); `= 1` the sun grazes the horizon.
- Sunrise bearing: requires `abs(latitude) + abs(declination) ≤ 90°`; `= 90°` the sun grazes the horizon; `> 90°` no sunrise.
- Horizon shadows are effectively infinite; sunrise/sunset bearings give direction only.
- Swing: use `1–4 h` from sunrise or sunset; stop at `4 h`. Errors about `0.2°` at `1 h`, `1.3°` at `2 h`, `4.6°` at `3 h`, `11.8°` at `4 h`, assuming exact sunrise/sunset time and bearings; easy/medium adds error.
- Swing at `3 h` is `<5°` (`4.6°`); at `4 h` it is `11.8°`.
- Declination: within about `±1°`; use an almanac for `1°` work. Near an equinox it changes about `0.4°/day`.
- Refraction makes visible sunrise a few minutes earlier; ignore it for shadow direction.
- Scope: noon and the `1–4 h` horizon swing.

All angles in this card are in degrees.
