# Core Field Card — Noon + Sunrise/Sunset Swing

All angles are in degrees.

Bearing is where the shadow points, clockwise from true north:

```text
0 = N      +90 = E      -90 = W      180 = S
```

To find north: `north_turn = -bearing`; positive means turn clockwise.

Use one clock for `time`, `noon`, and `sunrise`.

- `time` = the current time.
- `noon` = the time of the shortest shadow.
- `sunrise` = the actual sunrise time.
- `latitude`: `+` north, `−` south.
- `declination`: `+` north, `−` south.
- `stick_height` = height of the vertical stick.

**Clock noon.** If you need `noon` in advance:

```text
clock_noon ≈ 12:00 + 4 min/° × (standard_meridian − longitude)
```

`longitude`: `+` east, `−` west. `standard_meridian = 15 × UTC offset`.

Worst error about `±15 min` from the equation of time. Add `1 h` if daylight saving is active.

## Equations to remember

```text
declination = 23.45 * sin(equinox_angle)

sin(x) ≈ x / 60             0° ≤ x ≤ 33°
cos(x) ≈ 1 − (x / 85)²      0° ≤ x ≤ 57°
sin(90° − x) = cos(x)
cos(90° − x) = sin(x)

1. Noon direction:   latitude > declination -> 0 N; < -> 180 S
2. Noon length:      stick_height * tan(abs(latitude - declination))
3. Sunrise time:     sunrise = noon - 6 h - 240 * tan(latitude) * tan(declination) min
4. Sunrise bearing:  -(90 + declination / cos(latitude))
5. Sunrise/sunset swing (1–4 h): k = hours/10; turn = 15 * sin(latitude - k*declination) * hours
```

## 1. Noon direction

At `time = noon`, compare `latitude` and `declination`:

```text
latitude > declination  ->  bearing 0    (shadow north)
latitude < declination  ->  bearing 180  (shadow south)
latitude = declination  ->  zero-length shadow; no direction
```

**Limits:** at the geographic pole there is no unique shortest shadow, so `noon` is undefined there.

## 2. Noon length

```text
noon_gap = abs(latitude - declination)
noon_shadow_length = stick_height * tan(noon_gap)
```

**Limits:**

- `noon_gap < 90`: finite shadow.
- `noon_gap = 90`: sun on the horizon; shadow effectively infinite.
- `noon_gap > 90`: sun below the horizon at noon; no shadow.

Geometric; refraction and the finite sun blur exact noon.

## 3. Sunrise time

Easy, below about `55°` latitude:

```text
sunrise_factor = tan(latitude) * tan(declination)
sunrise = noon - 6 h - 240 * sunrise_factor min
sunset = noon + 6 h + 240 * sunrise_factor min
```

Exact, above about `55°` or near polar day:

```text
day_half_length = (90 + arcsin(sunrise_factor)) / 15
sunrise = noon - day_half_length
sunset = noon + day_half_length
```

**Limits:**

- `abs(sunrise_factor) > 1`: no sunrise or sunset that day (polar day or night).
- `abs(sunrise_factor) = 1`: the sun grazes the horizon.
- At `60°` the easy version is about `15 min` off; use the exact version above `55°`.
- Refraction makes the visible sunrise a few minutes earlier; ignore it for shadow direction.

## 4. Sunrise direction

Medium, up to about `51°` latitude:

```text
sunrise_offset = declination / cos(latitude)
sunrise_bearing = -(90 + sunrise_offset)
```

Low latitude shortcut: if `abs(latitude) <= 22°`, `sunrise_offset = declination` is enough.

Exact, above about `51°` latitude:

```text
sunrise_offset = arcsin( sin(declination) / cos(latitude) )
sunrise_bearing = -(90 + sunrise_offset)
```

`sunrise_offset` is measured from west:

- positive: shadow south of west
- negative: shadow north of west

**Limits:**

- `declination / cos(latitude)` is within about `2°` up to `abs(latitude) = 51°`; at `60°` it is about `6°` off.
- Sunrise requires `abs(latitude) + abs(declination) <= 90°`.
- At `abs(latitude) + abs(declination) = 90°` the sun grazes the horizon.
- Above `90°` there is no sunrise.
- At the horizon the shadow length is effectively infinite; this line gives direction only.

## 5. Sunrise / sunset swing — 1 to 4 hours from the horizon

```text
Morning:
hours_from_sunrise = time - sunrise
k = hours_from_sunrise / 10
turn = 15 * sin(latitude - k*declination) * hours_from_sunrise
bearing = sunrise_bearing + turn

Afternoon:
hours_before_sunset = sunset - time
k = hours_before_sunset / 10
turn = 15 * sin(latitude - k*declination) * hours_before_sunset
bearing = sunset_bearing - turn

sunset_bearing = -sunrise_bearing
```

`turn` is signed: positive turns clockwise, negative turns counterclockwise.

**Limits:**

- Morning or afternoon, with the sun above `5°`.
- Use `1–4 h` from sunrise or sunset; stop at `4 h`.
- Accuracy: about `0.2°` at `1 h`, `1.3°` at `2 h`, `4.6°` at `3 h`, `11.8°` at `4 h`.
- Assumes accurate `sunrise`, `sunset`, and their bearings.

## Declination

If you do not already have the declination:

```text
equinox_angle = + days from nearest equinox   between Mar and Sep
                - days from nearest equinox   between Sep and Mar

declination = 23.45 * sin(equinox_angle)
```

**Limits:**

- Within about `±1°`; use an almanac for `1°` work.
- Near an equinox, declination changes about `0.4°` per day.
- Near a solstice it changes almost not at all; the solstice is about `92` days from an equinox.

## Hand sin/cos

tan(x) = sin(x) / cos(x)

```text
sin(x) ≈ x / 60             0° ≤ x ≤ 33°
cos(x) ≈ 1 − (x / 85)²      0° ≤ x ≤ 57°

sin(90° − x) = cos(x)
cos(90° − x) = sin(x)
```

## Distance

```text
1° latitude  ≈ 111 km
1° longitude ≈ 111 * cos(latitude) km
```

## Coverage

This card covers:

- the noon shadow
- the sunrise/sunset swing, 1–4 h from the horizon

This card covers only noon and the 1–4 h horizon swing.
