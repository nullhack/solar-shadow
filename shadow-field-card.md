# Shadow Bearing — Field Card

All angles in degrees. All `sin`/`cos` arguments are in degrees.  
Solar time: **12:00 = local solar noon**.

Bearing is signed from north:

```text
0 = N
−90 = W
+90 = E
±180 = S
```

## Legend

- `latitude` — latitude; `+` north, `−` south
- `declination` — solar declination; `+` north, `−` south
- `solar_hour` — local solar time; 12 = noon
- `bearing` — shadow direction from north
- `equinox_angle` — signed days from the nearest equinox, used directly as degrees
- `sunrise_angle` — signed sunrise offset; `+` = sun north of east / shadow south of west; `−` = sun south of east / shadow north of west
- `sunrise_hour` — solar time of sunrise
- `bearing_at_sunrise` — shadow bearing at sunrise
- `bearing_rate` — bearing change per hour
- `hours_from_noon` — `12 − solar_hour`
- `west_amount` — scaled west amount; 0 at noon, 1 at 6:00
- `noon_north` — scaled noon north component
- `meridian_angle` — angle from the noon shadow line
- `stick_height` — height of the vertical stick
- `noon_angle` — angular distance of the noon sun from overhead
- `noon_shadow_ratio` — noon shadow length divided by stick height
- `noon_shadow_length` — length of the shortest shadow

## 1. Declination

```text
equinox_angle = + (days from nearest equinox)   between Mar equinox and Sep equinox
                − (days from nearest equinox)   between Sep equinox and Mar equinox

declination = 23.45 * sin(equinox_angle)
```

At an equinox: `equinox_angle = 0`.  
At a solstice: `equinox_angle = ±90`.  
One day is about `1°`.

## 2. 6:00–9:00 — sunrise rule

```text
sunrise_angle = arcsin( sin(declination) / cos(latitude) )

sunrise_hour = 6 − 4 * ( sin(latitude) * sin(declination) )
                    / ( cos(latitude) * cos(declination) )

bearing_at_sunrise = −(90 + sunrise_angle)

bearing_rate = 15 * sin(latitude)

bearing = bearing_at_sunrise
        + bearing_rate * (solar_hour − sunrise_hour)
```

**Valid when:**

```text
|declination| + |latitude| ≤ 90°
```

Above that: no sunrise that day — polar day or polar night.  
At exactly `90°`, the sun just grazes the horizon.

## 3. 9:00–10:00 — bridge

```text
bearing_9am  = 6–9 rule at 9:00
bearing_10am = 10–12 rule at 10:00

bearing = (bearing_9am + bearing_10am) / 2
```

## 4. 10:00–12:00 — noon rule

```text
hours_from_noon = 12 − solar_hour

west_amount = sin(15 * hours_from_noon)

noon_north = sin(latitude − declination)

meridian_angle = 90 * west_amount
                 / (west_amount + abs(noon_north))

bearing = −meridian_angle          if latitude ≥ declination
bearing = −180 + meridian_angle    if latitude < declination
```

At noon:

```text
west_amount = 0  →  meridian_angle = 0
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

## 5. Afternoon — mirror of morning

```text
mirror_hour = 24 − solar_hour

bearing = −( morning bearing at mirror_hour )
```

Examples:

```text
13:00 mirrors 11:00
14:00 mirrors 10:00
15:00 mirrors 9:00
```

## Accuracy

- **6:00–9:00:** typically 1–4°; worst about 8° at 9:00
- **9:00–10:00:** worst about 10°
- **10:00–12:00:** typically 3–6°; worst about 10° at 10:00
- **11:00–12:00:** worst about 6°

## Field notes

- Use **solar time**. The shortest shadow occurs at true solar noon.
- Latitude and declination give the noon shadow’s length and direction, but not the clock time of noon; clock noon also needs longitude, time zone, and the equation of time.
- If `sunrise_hour > 6:00`, the 6:00 value is before sunrise — start at `sunrise_hour`.
- Near sunrise and sunset, shadows are long and direction changes quickly.
- Near the `90°` limit, the sunrise rule is rough.
