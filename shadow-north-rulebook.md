# Finding North From One Shadow — Rulebook

Three parts:

- **Part 1** — Singapore quick method: stick + clock + tape, no date, no tables of the sun.
- **Part 2** — General method: exact formulas for any latitude.
- **Part 3** — Reference: season tables, anchors, inverse problems.

Notation is shared by all three parts — see the Symbols table in Part 2.

---

# Part 1 — Singapore quick method (L = 1.35° ≈ equator)

## Quick card

```
t = hours from true solar noon (SG clock: noon is ~13:05; 4 min = 1 deg)

X0 from the clock (same all year, morning and afternoon):
  |t|:  0.5    1      2      3      4      5
  X0:   0.13   0.27   0.58   1.00   1.73   3.73

R = shadow length / stick height   (tape)

ratio = X0 / R = sin(rot):
  ratio >= 0.85 (usual):  gap = (R - X0)/R in percent, root = sqrt(gap),
                          rot = 90 - 8 x root
  0.3 < ratio < 0.85:     rot from anchor table (Step 3)
  ratio <= 0.3:           rot = 57 x ratio

Turn the shadow TIP by rot toward the side the noon shadow falls:
  late Sep - late Mar (noon shadow north): morning clockwise,
                                           afternoon counter-clockwise
  mid Apr - late Aug  (noon shadow south): senses flip; the turn
                                           lands on south, north is
                                           the opposite end
```

## What you need

- one straight stick, planted **vertical** (check with a plumb line — a lean ruins it)
- a clock (any clock; its offset is calibrated once)
- a tape, or any way to compare two lengths

## One-time setup: solar noon

Around midday, mark the shadow tip every few minutes. The **shortest
shadow of the day** lies on the north–south line, and the instant it
happens is **true solar noon**. On Singapore clocks that is ≈ 13:05 all
year (±15 min with the seasons).

From then on:

```
t = hours between the reading and solar noon (morning negative, afternoon positive)
tolerance: 4 minutes of clock = 1 degree of angle
```

## Step 1 — X₀ from the clock

X₀ is the shadow tip's sideways (east–west) reach from the north–south
line, in stick-heights:

```
X0 = tan(15 deg x t)
```

| \|t\| | 0.5 h | 1 h | 2 h | 3 h | 4 h | 5 h | 5.5 h |
|---|---|---|---|---|---|---|---|
| X₀ | 0.13 | 0.27 | 0.58 | 1.00 | 1.73 | 3.73 | 7.60 |

**This table never changes with the date.** The sun's east–west motion is
pure rotation; the seasonal tilt slides the shadow north–south only.
(Full reason: the sun's east component `cos D·sin H` and its height
`cos D·cos H` share the factor `cos D`, which cancels in the ratio.
Singapore's 1.35° of latitude bends X₀ by less than 4% even in the worst
case — solstice, 5 h from noon — and that is absorbed in the accuracy
notes below.)

## Step 2 — R from the tape

Lay the stick down against the shadow and compare:

```
R = shadow length / stick height
```

Example: 59 cm shadow, 100 cm stick → R = 0.59.
Measure base to tip, middle of the fuzzy edge (penumbra).

The season is already inside this number — the shadow grows and shrinks
through the year by itself — which is why no calendar appears anywhere.

## Step 3 — rot, the angle from shadow to the north–south line

Exact relation, valid all year at the equator:

```
sin(rot) = X0 / R        (call this ratio = X0 / R)
```

Why: the tip's sideways reach X₀ and the shadow R are two sides of a
right triangle whose third side is the north–south reach; rot is the
angle at the pole base, so sin(rot) = opposite/hypotenuse = X₀/R.

Three hand routes, by how big the ratio is:

**Case A — ratio ≥ 0.85** (the usual reading: anything 2 h+ from noon, plus
near-noon hours outside solstice weeks). Work with the *gap* between
shadow and sideways reach:

```
gap  = (R - X0) / R      written as a percent
root = sqrt(gap)
rot  = 90 - 8 x root
```

(Origin: cos(rot) = sqrt((1−ratio)(1+ratio)) ≈ sqrt(2·gap) since ratio ≈ 1;
in degrees rot ≈ 90 − 57.3·sqrt(2·gap), and 57.3·sqrt(2) = 81, i.e. 8 per
percent-root.)

Square gaps give instant answers:

| gap | 1% | 4% | 9% | 16% | 25% | 36% | 49% |
|---|---|---|---|---|---|---|---|
| root | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| rot | 82° | 74° | 66° | 58° | 50° | 42° | 34° |

Between squares, split the difference (gap = 20% → root ≈ 4.5 → rot ≈ 54°).
Accuracy of Case A: under 0.5° for gap ≤ 15%, under 1° up to gap ≈ 40%.

**Case B — 0.3 < ratio < 0.85** (stubby shadows: within ~±1.5 h of noon in
May–Jul and Nov–Jan). Read rot from the ratio, interpolate between rows:

| ratio | 0.3 | 0.4 | 0.5 | 0.6 | 0.7 | 0.8 | 0.85 |
|---|---|---|---|---|---|---|---|
| rot | 17° | 24° | 30° | 37° | 44° | 53° | 58° |

**Case C — ratio ≤ 0.3** (sun nearly overhead, ~30 min around a solstice
noon):

```
rot = 57 x ratio        (at most ~17 deg)
```

At this point the shadow is short and near the meridian anyway — within
~15 min of solar noon just read the shadow itself as the north–south
line, no math.

## Step 4 — turn to north

Always turn the shadow **tip toward the side the noon shadow falls on**.
That side is known without calculation:

| Season | Noon shadow | Morning | Afternoon |
|---|---|---|---|
| late Sep → late Mar (sun south) | points NORTH | turn tip **clockwise** by rot | turn tip **counter-clockwise** by rot |
| mid Apr → late Aug (sun north at noon) | points SOUTH | turn tip **counter-clockwise** — lands due south, north is the opposite end | turn tip **clockwise** |

Sanity test: at solar noon the shadow points to the same side you turned
toward. If it does not, wrong season row or wrong turn direction.

## Worked examples

**October 5, clock 11:05** (2 h before solar noon):

```
X0    = 0.58                       (Step 1 table)
R     = 0.59                       (tape: shadow is 0.59 stick-heights)
ratio = 0.58/0.59 = 0.98           Case A
gap   = (0.59-0.58)/0.59 = 1.7%    root = 1.3
rot   = 90 - 8 x 1.3 = 80 deg      (exact: 79.4)
Morning, October -> turn shadow 80 deg CLOCKWISE. That is north.
```

**December 21, clock 11:05** (same hour, same X₀ = 0.58):

```
R     = 0.77                       (low winter sun: longer shadow)
ratio = 0.58/0.77 = 0.75           Case B -> rot = 49 deg
      (Case A also works: gap = 24%, root = 5, rot = 50)
Morning, December -> turn shadow 49 deg CLOCKWISE. That is north.
```

Same clock, same stick — the tape alone carried the season.

## Alternative route: know the date instead of measuring

If you know the season (or measured it once at noon, see Cross-checks),
skip the tape: rot by hours from noon and declination D (exact at the
equator; at Singapore the table reads ~3°/|t| high, see Accuracy):

| hours from noon | D=3° | D=7° | D=12° | D=16° | D=20° | D=23.4° |
|---|---|---|---|---|---|---|
| ±0.5 h | 68° | 47° | 32° | 24° | 20° | 17° |
| ±1 h | 79° | 65° | 51° | 42° | 35° | 31° |
| ±2 h | 84° | 76° | 68° | 60° | 54° | 49° |
| ±3 h | 86° | 80° | 74° | 68° | 63° | 59° |
| ±4 h | 87° | 82° | 77° | 72° | 67° | 63° |
| ±5 h | 87° | 83° | 78° | 73° | 69° | 66° |

When each D applies (D = 23.45·sin(e°), e = days from nearer equinox):

| D | dates |
|---|---|
| 3° | ±1 week around Mar 20 / Sep 22 |
| 7° | ~2.5 weeks out: early Oct, early Mar, early Apr, mid Sep |
| 12° | late Oct, late Feb, mid Apr, late Aug |
| 16° | early Nov, early Feb, early May, early Aug |
| 20° | late Nov, late Jan, late May, late Jul |
| 23.4° | ±1 week around Jun 21 / Dec 21 |

Reading the table: 2 h+ from noon the shadow is nearly east–west (big
turn, 60–88°, slow-moving — the stable hours). Inside ±1 h in the hot
months the angle collapses toward the meridian (17–35°). Inside ±30 min
at equinox it swings fast — avoid.

## Cross-checks (optional)

```
north reach of the tip:   sqrt(R^2 - X0^2)   in stick-heights
  compare with the season prediction (D/57.3) x sqrt(1 + X0^2)
  a big mismatch = clock, tape, or a leaning stick

season from one noon reading (shortest shadow of the day):
  D = 57.3 x R_noon - 1.35
  Oct noon, R_noon = 0.12:  D = 5.4 deg

altitude form (no tape, rough ground): sight from stick top to
shadow tip; the drop angle a satisfies tan(a) = 1/R, and
  sin(rot) = X0 x tan(a)

eye check in Case A: the shadow lies 8 x root degrees away from the
east-west line (Oct example: ~10 degrees off east-west)
```

## Accuracy and limits

```
normal total error:              1 to 2 degrees
tape: 1 cm on a 59 cm shadow:    ~1.5 degrees on rot (the gap is small -
                                 pull the tape tight)
clock near equinox noon:         up to 9 deg of rot per minute (worst regime)
clock in solstice weeks:         ~0.5 deg per minute (forgiving)
latitude bias (L = 1.35 deg):    rot reads ~3 deg/|t| too big:
                                 subtract ~2 deg at |t| = 1-1.5 h,
                                 ignore at |t| >= 2 h;
                                 worst +13% relative within 30 min of
                                 an equinox noon
sun below ~5 deg altitude:       shadow long and fuzzy - skip
within ~15 min of solar noon:    the shadow IS the north-south line
```

Best practice: read 2+ hours from solar noon in any season, or near noon
in solstice weeks.

---

# Part 2 — General method (any latitude)

## Symbols (one name per quantity, used everywhere)

| Symbol | Name | Meaning |
|---|---|---|
| `L` | latitude | your latitude, degrees, + = north |
| `D` | declination | sun's declination magnitude, 0–23.45° (signed form `δ` = ±D, + = north) |
| `δ` | signed declination | ±D; + = sun north of the equator (Mar–Sep), − = south (Sep–Mar). Used in the bearing and parabola forms |
| `e` | equinox days | days since the nearer equinox (Mar 20 / Sep 22) |
| `d` | solstice days | days until the next solstice (Jun 21 / Dec 21) |
| `t` | time | hours from **true solar noon** (AM/PM mirror — same value both sides) |
| `h` | height | stick height |
| `R` | ratio | shadow length / stick height (tape measurement) |
| `X₀` | equator east | shadow-tip **east** coordinate if you were on the equator, per 1 m pole = tan(15t) |
| `Y₀` | equator north | shadow-tip **north** coordinate at the equator, per 1 m pole, signed (+ = tip north = sun south) |
| `f` | latitude factor | divisor `cos L − sin L·Y₀`; ground shadow = equator shadow / f; f → 0 at sunrise/sunset |
| `N` | north numerator | `sin L + cos L·Y₀`; north coordinate Y = h·N/f |
| `X, Y` | ground tip | real tip coordinates at latitude L: X = h·X₀/f, Y = h·N/f |
| `rot` | rotation | angle to rotate the shadow line onto true north |
| `B` | bearing | shadow-tip bearing clockwise from north: 0 = N, 90 = E, 180 = S, 270 = W (optional; `rot` stays primary) |
| `B₀` | noon bearing | noon shadow bearing: 0° if δ < L (shadow north), 180° if δ > L (shadow south); undefined at δ = L |

Constants: `57.3 = 180/π` (deg↔rad), `15` = degrees of hour angle per hour, `4 min clock = 1°`.

## The 5-line version (complete math)

```
1. D  = 23.45 · sin(e°)           (e = days since Mar 20 / Sep 22, whichever nearer)
2. X0 = tan(15·t)                 (t = hours from TRUE solar noon; west if morning)
3. Y0 = tan(D)·√(1 + X0²)         (+ if sun SOUTH of you; − if sun north, i.e. tropics D>L)
4. f  = cos L − sin L·Y0          (latitude factor)
   N  = sin L + cos L·Y0          (north numerator)
   X  = h·X0/f,   Y = h·N/f       (ground tip — only needed to predict/place the shadow)
5. rot = atan( X0 / N )           (f cancels in the ratio X/Y — never needed for north)
```

Senses: rotate the **morning** shadow **clockwise** by rot, the **afternoon**
shadow **counter-clockwise** (sun south). If `N < 0` the tip
is south of the pole: rotate to the far end by `180 − rot`.

Error budget: step 1 (circular-orbit assumption) is the ONLY approximation —
±0.7° max in D, propagating to ~1–2% in X and <1° in rot. Steps 2–5 are exact
geometry (verified against an independent 3D solar-vector computation to
0.00° at latitudes 0/10/30/51 and hours 1/2/3 before noon). The optional
bearing and parabola forms later in this part are memory aids; they are not
part of the exact 5-line chain.

## Physical meaning of the pieces

- `X₀`: the tip's east distance **if you were on the equator** — set by the
  hour alone (the sun's daily circle there is vertical; date and latitude
  cannot move it).
- `Y₀`: the same equatorial tip's north distance — set by the season alone.
- `f` (latitude factor): the ground shadow is the equator shadow divided by
  f — a uniform stretch (1/f) of the whole picture. f = 1 at the equator,
  f → 0 near sunrise/sunset (shadow infinitely long).
- `N` (north numerator): `sin L` = latitude's contribution (tilt of the
  celestial equator), `cos L·Y₀` = the season's. N > 0 → tip north of pole;
  N < 0 → south (tropics when D > L); N = 0 → sun overhead, direction
  undefined.
- `rot = atan(X₀/N)`: the stretch cancels in the ratio — direction needs only
  X₀ and N, which is why step 5 carries no f. Latitude never corrects
  X₀ itself; on the ground X stretches (×1.8 at L=51 in Oct, ×4 on Dec 21),
  but uniformly with Y, so the angle formula stays clean.

## Step 0 — True solar noon (calibrate once per site)

Mark the shadow tip every few minutes around midday; the **shortest-shadow
instant is true solar noon**. Measure `t` from that instant, not from the
clock (Singapore clock ≈ 13:05 = 12:00 + ~45 min longitude offset + EoT ±15 min).

## Step 1 — D from the date

| Method | Formula | Validity |
|---|---|---|
| Calculator | `D = 23.45 · sin(e°)` | all e ≤ 90 |
| Hand band 1 | `D = 0.40 · e` | e ≤ 30 |
| Hand band 2 | `D = 23.4 − 0.0031 · d²` | e > 30 |

Seam agrees: e=30 → 12.0° vs d=61 → 11.9°. Year accuracy ±0.8°.

| e | 5 | 13 | 20 | 30 | 40 | 50 | 60 | 70 | 80 | 90 |
|---|---|---|---|---|---|---|---|---|---|---|
| D | 2 | 5.3 | 8 | 11.7 | 15 | 18 | 20 | 22 | 23 | 23.45 |

Season sign: **Sep 22 → Mar 20** sun south of you → noon shadow points
**north**. **Mar 20 → Sep 22** sun north; mid-latitudes still north shadow
at noon; **noon shadow points SOUTH only in the tropics when D > L**.

Ephemeris-grade D (±0.01°), if ever needed (here δ is signed and λ_sun is
the sun's ecliptic longitude — neither is used anywhere else):

```
sin δ = sin ε · sin λ_sun,  ε = 23.44°
λ_sun = L₀ + 1.915°·sin g + 0.020°·sin 2g
L₀ = 280.460 + 0.9856474·n,   g = 357.528 + 0.9856003·n
n = days from J2000 (Jan 1 2000, 12:00 UT)
```

## Step 2 — X₀: east part (hour only — never date, never latitude)

| t from noon | ±0.5 h | ±1 h | ±2 h | ±3 h | ±4 h | ±5 h |
|---|---|---|---|---|---|---|
| X₀ = tan(15t) | 0.13 | 0.27 | 0.58 | 1.00 | 1.73 | 3.73 |
| √(1+X₀²) | 1.01 | 1.03 | 1.16 | 1.41 | 2.00 | 3.86 |

## Step 3 — Y₀: north part at the equator

```
Y0 = tan(D) · √(1+X0²),   hand: tan(D) ≈ D / 57.3
```

Example Oct 5 (D = 5.3), t = 2 h: Y₀ = 0.0925 × 1.16 = **0.107 m per m pole**.

## Step 4 — Latitude correction (EXACT master formula)

X₀ enters **raw** — latitude never changes it inside the formula. Latitude
only enters the north numerator N:

| Case | Formula |
|---|---|
| Sun south of you (normal) | `rot = atan( X₀ / (sin L + cos L · Y₀) )` |
| Sun north of you (tropics, D > L) | `rot = atan( X₀ / (sin L − cos L · Y₀) )` |
| N < 0 (tip south of pole, sun passed overhead) | rotate to the **far end** by `180 − atan(\|X₀/N\|)` |

Equivalent one-line direction law (H = 15t; sun south, δ = −D):

```
tan(rot) = |sin H| / (sin L·cos H + cos L·tan D)
```

(At L = 0 this reduces to the equator law tan(rot) = |sin H|/tan D; the
sign convention for sun-north cases is handled by the Y₀ sign in step 3.)

Verified at t = 2 h before noon, Oct 5 (δ = −5.8° ephemeris):

| L | X₀ | N | f | X ground | Y ground | rot (3D) | rot (formula) |
|---|---|---|---|---|---|---|---|
| 0° | 0.577 | 0.117 | 1.000 | −0.577 | +0.117 | 78.51° | 78.51° |
| 10° | 0.577 | 0.289 | 0.965 | −0.599 | +0.300 | 63.39° | 63.39° |
| 30° | 0.577 | 0.602 | 0.807 | −0.715 | +0.745 | 43.82° | 43.82° |
| 51° | 0.577 | 0.851 | 0.538 | −1.073 | +1.582 | 34.15° | 34.15° |

Higher latitude → smaller rot (shadow hugs the meridian) — the quantitative
reason the watch-compass hack survives at mid-latitudes and dies at the
equator. Tropical example: L=10, D=23.4, t=2 h → 180 − 61 = **119°** from
shadow to north.

Equator lists, exact to 4 decimals (any date):

| t before noon | 0.5 h | 1 h | 2 h | 3 h | 4 h | 5 h |
|---|---|---|---|---|---|---|
| 3D tip east = X₀ | 0.1317 | 0.2679 | 0.5774 | 1.0000 | 1.7321 | 3.7321 |
| 3D tip north = Y₀ (D=5.8) | 0.1025 | 0.1052 | 0.1174 | 0.1438 | 0.2033 | 0.3927 |

## Step 5 — atan without a calculator

| Ratio x = X₀ / N | rot |
|---|---|
| x ≤ 0.3 | 57.3 · x |
| x = 0.26 | 15° |
| x = 0.5 | 27° |
| x = 1.0 | 45° |
| x = 2.0 | 63° |
| x = 3.0 | 72° |
| x ≥ 3 | 90 − 57.3/x |

Between anchors: straight lines (±1.5°). For x > 1 you can always flip:
rot = 90 − atan(1/x). Polynomial alternative on [0,1]:
`atan(x) ≈ 45x + x(1−x)(12.5 + 10x²)` (±0.42°).

## Simplified hand sin/cos

```text
sin(x) ≈ x / 60             0° ≤ x ≤ 33°
cos(x) ≈ 1 − (x / 85)²      0° ≤ x ≤ 57°

sin(90° − x) = cos(x)
cos(90° − x) = sin(x)
```

Worst error is about 1.1°.

## Hand sin/cos — minimax piecewise (0–90°)

For hand work, use the tangent line at one end and the parabola at the other.
The split is chosen to equalize the two errors, not at the midpoint.

Let `x` be the angle in degrees and `57.3 = 180/π`.

| function | range | hand rule |
|---|---|---|
| `sin x` | `0 ≤ x ≤ 34.47°` | `x / 57.3` |
| `sin x` | `34.47° ≤ x ≤ 90°` | `1 − ((90 − x) / 57.3)² / 2` |
| `cos x` | `0 ≤ x ≤ 55.53°` | `1 − (x / 57.3)² / 2` |
| `cos x` | `55.53° ≤ x ≤ 90°` | `(90 − x) / 57.3` |

Best split and max absolute error:

| function | split | max abs error |
|---|---|---|
| `sin` | `34.47°` | `0.0356` |
| `cos` | `55.53°` | `0.0356` |

The error is in sine/cosine value; at the split it is about `2.5°` of angle.
The practical rounded split `sin 35° / cos 55°` gives `0.037`, still about
`2.5°`. Sin and cos are mirrors — `sin x = cos(90° − x)` — so the two splits
add to 90°.

Outside 0–90° use symmetry: `sin(180° − x) = sin x`,
`sin(−x) = −sin x`, `cos(180° − x) = −cos x`, `cos(−x) = cos x`.

These are the sin/cos counterparts of Step 5. Use them for `sin δ`, `cos L`,
`tan δ = sin δ / cos δ`, and the master formula when no calculator is
available. Near 0° the linear rule is best; near 90° the quadratic rule is
best.

## Step 6 — Rotate the shadow onto north

The shadow is a **line** (two ends); north is the end it points to at solar noon.

| Season | Morning | Afternoon |
|---|---|---|
| Noon shadow NORTH (normal everywhere; tropics in winter) | rotate shadow **CLOCKWISE** by rot | rotate **COUNTER-CLOCKWISE** by rot |
| Noon shadow SOUTH (tropics, D > L) | senses and ends mirrored: turn by rot lands on south; north = far end (`180 − rot` from the tip direction) | mirrored likewise |

## Step 7 — Rules of thumb (latitude included)

| # | Rule | Formula / numbers | Accuracy |
|---|---|---|---|
| 1 | Master | `rot = atan(X₀/N)`, N = sin L + cos L·Y₀ | exact |
| 2 | Equator shortcut | `rot = atan(\|sin(15t)\| / tan D)` | exact |
| 3 | Equator, no date (Part 1) | `sin(rot) = X₀/R`, R = shadow in stick-heights | exact at L=0 |
| 4 | Minutes form, any L | `rot = atan( 0.25·m / (57.3·sin L + D·cos L) )`, m = min from noon. Checks: equator D=5.3 m=30 → 55° (exact 54.6); L=51, Dec 21, m=30 → 7° | ±1° |
| 5 | Equinox weeks (D ≤ 8), \|t\| ≥ 2 h | north ≈ **perpendicular to shadow**; equator error ≈ D/\|sin(15t)\| ≤ 2D at t=2h; shrinks with latitude | 2–10° |
| 6 | Solstice weeks (D ≥ 20) | equator: t=±0.5h→17°, ±1h→31°, ±2h→49°; clock costs only ~0.5°/min; ±20 days date error irrelevant | ±2° |
| 7 | Watch compass | hour hand → sun, bisect angle to 12 = meridian. It is rule 1 with sin L = 1 forced: works mid-lat ±10–25°, **fails near equator** (origin: Baden-Powell 1899/1908; it assumes the sun's azimuth sweeps uniformly, which is only near-true at mid-latitudes) | rough |
| 8 | Latitude freebie | noon shadow = `tan(L − D)·h` on the meridian. L=51 Dec: 74.4° → 3.6 m/m north; L=51 Jun: 27.6° → 0.52 north; L=10 Jun: 13.4° → 0.24 **south** | ±1° |

## Step 8 — Morning split: 6–9 sunrise, 9–12 noon

The noon rule is a near-noon approximation: it ignores the sunrise tilt.
Near sunrise the shadow is still close to its sunrise direction, so use the
sunrise rule instead. Both rules give `rot`, the same angle defined in Step 4.

### 6:00–9:00 — sunrise rule

```
sunrise_tilt = arcsin( sin δ / cos L )
rot_sunrise  = 90 + sunrise_tilt

u = hours after sunrise
rot = rot_sunrise - 15 sin L · u
```

Use only while the sun is up. Near sunrise the shadow turns at about
`15 sin L` °/h: almost not at all at the equator, about 10°/h at L=40,
about 13°/h at L=60. The signed `L` automatically reverses the turn in the
southern hemisphere.

Sunrise time (solar time), if needed:

```
H0 = arccos( -tan L · tan δ )
sunrise = 12 - H0/15
u = solar_time - sunrise
```

### 9:00–12:00 — noon rule

```
h = 15 · |t|        (t = hours from solar noon; morning negative)

tan(rot) = tan(h) / sin(L - δ)
```

or, without quadrant mistakes:

```
rot = atan2( tan(h), sin(L - δ) )
```

Time shortcuts:

| solar time | `tan(rot)` |
|---|---|
| 9am | `1.00 / sin(L - δ)` |
| 10am | `0.58 / sin(L - δ)` |
| 11am | `0.27 / sin(L - δ)` |
| noon | `0` if `L > δ`; `180` if `δ > L`; undefined if `L = δ` |

If using the `tan` form and the right side is negative, add 180°.

### Accuracy of the split

Worst error over `L = 0…60°`, `δ = ±23.45°`, sun up:

| Rule | 7am | 8am | 9am | 10am | 11am |
|---|---|---|---|---|---|
| Sunrise, 6–9 | 2° | 4° | 8° | — | — |
| Noon, 9–12 | — | — | 10° | 7° | 4° |

At 9am either rule is acceptable; the split switches to the noon rule.
No sunrise/sunset if `|L| + |δ| > 90°` (polar day/night). At high-latitude
winter the sun may not rise before 9am, so the sunrise rule has no reading.

Check: 40N equinox -> 9am 57°, 10am 42°, 11am 23°, noon 0°.

### Hand-only version — restricted domain

For a single field domain, use all three:

```
|L| < 34.47°      |δ| ≤ 23.45°      |L − δ| ≤ 34.47°
```

The last condition means the noon sun is at least 55.5° high. Every angle
then stays on the hand branches:

```
sin δ      ≈ δ / 57.3
sin L      ≈ L / 57.3
cos L      ≈ 1 − (L / 57.3)² / 2
sin(L − δ) ≈ (L − δ) / 57.3
```

**6:00–9:00 — hand sunrise rule**

```
sunrise_tilt ≈ δ / (1 − (L / 57.3)² / 2)
rot_sunrise  = 90 + sunrise_tilt

u = hours after sunrise
rot = rot_sunrise − 15 · (L / 57.3) · u
```

The arcsin is dropped; it costs about 1° of tilt at the edge of the domain.
`L` and `δ` are in degrees. The first two restrictions are enough for this
rule; `|L − δ| ≤ 34.47°` is mainly the noon rule's domain.

**9:00–12:00 — hand noon rule**

```
h = 15 · |t|
d = L − δ

rot = atan2( 57.3 · tan(h), d )
```

| solar time | `rot` |
|---|---|
| 9am | `atan2(57, d)` |
| 10am | `atan2(33, d)` |
| 11am | `atan2(15, d)` |
| noon | `0` if `d > 0`; `180` if `d < 0`; undefined if `d = 0` |

The `atan2` form handles the sign of `d` automatically.

Worst error in this restricted domain against the exact Step 4 result, sun up:

| Rule | 6am | 7am | 8am | 9am | 10am | 11am |
|---|---|---|---|---|---|---|
| Hand sunrise | 1.5° | 3.1° | 4.8° | 8.2° | — | — |
| Hand noon | — | — | — | 10.1° | 7.0° | 4.3° |

The hand sine adds at most about 2.5° to the exact sunrise rule; at 9am the
linear sunrise rotation itself is already the main error. In the noon rule
the hand sine changes the 9–11am result by at most about 1.8°; the rest is
the near-noon rule's own error.

Fallback: Step 4 exact master formula (`rot = atan(X0/N)`), especially when
`L` is close to `δ`.

## 6am vs sunrise — why cos multiplies vs divides

These are two different moments, not two approximations of the same angle:

- **6:00 solar** fixes the hour angle at `H = −90°`.
- **Sunrise** fixes the sun's altitude at `U = 0`.

That difference is the whole reason one offset uses `cos L` as a multiplier
and the other uses it as a divisor. Here `rot` is the rulebook angle from
north toward west; on the morning side `rot = 90 + offset`, where `offset`
is the signed angle from the west axis toward south.

### Sun components

With `H` signed (negative morning):

```text
E = −cos δ · sin H
N =  cos L · sin δ − sin L · cos δ · cos H
U =  sin L · sin δ + cos L · cos δ · cos H
```

`E` is east, `N` is north, `U` is up. The shadow points opposite the sun.

### 6:00 solar — cos multiplies

At 6am `H = −90°`, so `sin H = −1` and `cos H = 0`:

```text
E = cos δ
N = cos L · sin δ
```

The shadow is west and south (for positive δ). Its angle from west toward
south is

```text
tan(offset_6) = (cos L · sin δ) / cos δ
              = cos L · tan δ

offset_6 = atan( cos L · tan δ )
rot_6    = 90 + offset_6
```

The north component is literally `cos L · sin δ`: the declination offset is
projected onto the horizon by `cos L`. Hence the **multiply**.

Hand form for `|δ| ≤ 23.45°`:

```text
offset_6 ≈ δ · cos L
rot_6    ≈ 90 + δ · cos L
```

Worst error is about `0.52°` over all latitudes and solar declinations.

### Sunrise — cos divides

At sunrise `U = 0`:

```text
sin L · sin δ + cos L · cos δ · cos H = 0
cos H = −tan L · tan δ
```

Substitute into `N`:

```text
N = cos L · sin δ − sin L · cos δ · cos H
  = sin δ / cos L
```

The sun is on the horizon, so its horizontal direction has length 1. The
angle from west therefore satisfies

```text
sin(offset_rise) = sin δ / cos L
offset_rise = arcsin( sin δ / cos L )
rot_rise    = 90 + offset_rise
```

The `1/cos L` comes from the altitude-zero condition, not from a projection
at a fixed hour angle.

Hand form:

```text
offset_rise ≈ δ / cos L
rot_rise    ≈ 90 + δ / cos L
```

Use for `|δ| + |L| ≤ 75°`; the worst error there is about `2.1°`. At
`|L| ≤ 20°` the simpler `offset_rise ≈ δ` is within about `1.5°`; at
`|L| ≤ 10°` it is within about `0.4°`. The `75°` bound is an accuracy limit:
sunrise itself exists up to `|δ| + |L| = 90°`.

### Same day, two different times

For `L = 40°`, `δ = +23.45°`:

| moment | exact offset | hand offset | exact `rot` | hand `rot` |
|---|---:|---:|---:|---:|
| 6:00 solar | `18.4°` | `18.0°` | `108.4°` | `108.0°` |
| sunrise ≈ 4:35 | `31.3°` | `30.6°` | `121.3°` | `120.6°` |

6am uses `atan(cos L · tan δ)`; sunrise uses `arcsin(sin δ / cos L)`. Using
the sunrise value at 6am would be off by about `12°`: the shadow has already
swung from `31.3°` south of west at sunrise to `18.4°` south of west at 6am.

**Short version:**

```text
6:00 solar:  rot ≈ 90 + δ · cos L
sunrise:     rot ≈ 90 + δ / cos L
```

`δ` and `L` are in degrees. The first is the 6am shortcut; the second is the
sunrise anchor used by the 6–9 rule.

## Bearing form — optional bridge

`rot` measures from the shadow line to the meridian. If you want an absolute
compass bearing `B` (clockwise from north), the exact closed form is

```
B = atan2( cos δ·sin H,  sin(L − δ) − cos δ·sin L·(1 − cos H) )
```

with `H = 15°·t` signed (morning negative). This is the same geometry as
steps 2–4, rewritten without the intermediate `X₀`, `Y₀`, `f`.

First order in `H` (near noon):

```
B ≈ B₀ + H · cos δ / sin(L − δ)
B₀ = 0°   if δ < L   (noon shadow points north)
B₀ = 180° if δ > L   (noon shadow points south)
```

`H` in degrees. The coefficient is the noon azimuth rate already listed in
Part 3. It diverges when the noon sun is overhead (`δ = L`, tropics only);
there the bearing is undefined and the linear form fails.

Relation to `rot`: for the normal case `δ < L`, `B = B₀ ± rot`, with `+` in
the morning and `−` in the afternoon (mod 360°). For `δ > L` the shadow
ends swap: north is the far end, so `B = B₀ ∓ rot` and `B₀ = 180°`. The
exact `atan2` form handles both cases automatically.

Why the rulebook uses `rot`: a relative angle has no 0°/180° ambiguity, no
modulo arithmetic, and no branch at `δ = L`. `B`/`B₀` are provided only for
readers who want a compass bearing.

## Exact geometry behind all of it (derivation annex)

Per 1 m pole, H = 15°·t, U = sin(altitude) = sin L·sin δ + cos L·cos δ·cos H:

```
X = cos δ·sin H / U        (east)
Y = (sin L·cos δ·cos H − cos L·sin δ) / U   (north)
```

Equator special case (L=0): `X = tan H`, `Y = −tan δ·sec H` — the tip
traces a hyperbola `Y² − tan²δ·X² = tan²δ` (a straight E–W line at
equinox, vertex |tan δ| at noon). Latitude acts as a Möbius map on the
equatorial tip:

```
f = cos L − sin L·Y0        (latitude factor)
X = X0/f,   Y = N/f,        N = sin L + cos L·Y0
```

`f = sin(altitude)/(cos δ·cos H)` → f = 0 exactly at sunrise/sunset
(infinite shadow), f > 0 all day. The stretch 1/f cancels in X/Y,
which is why the direction formula (step 5) never carries it.

## Parabolic shadow-tip approximation (memory aid)

The exact tip curve is a conic. Near noon it is almost a parabola. The
simplest form that matches the noon point and the noon curvature is

```
Y ≈ tan(L − δ) − (tan δ / 2) · X²        (per 1 m pole)
```

For a pole of height `h`, with `X` and `Y` in metres:

```
Y/h ≈ tan(L − δ) − (tan δ / 2) · (X/h)²
```

`X` is the tip's east coordinate (positive east, negative west); `Y` is its
north coordinate (positive north). At `X = 0` this gives the noon shadow
`tan(L − δ)`, signed. The quadratic term is the exact second derivative at
noon: `d²Y/dX² = −tan δ`. So the formula is the osculating parabola at the
noon vertex.

One-line derivation: at noon `X = 0`, `Y = tan(L − δ)`, and `dY/dX = 0`;
differentiating the exact curve twice gives `d²Y/dX² = −tan δ`. Matching
value and curvature gives the formula above. Latitude enters only by
shifting the vertex by `tan(L − δ)`; to this order it does **not** change
the curvature. That is the sense in which “shift the y axis for different
latitudes” works.

Exact cases:

- `δ = 0` (equinox): `Y = tan L` for every `X` — the true curve is the
  straight E–W line, and the parabola reduces to it exactly.
- `L + δ = 90°` (polar circle, e.g. `L = 66.55°` at the June solstice):
  the true conic is exactly a parabola, and the formula is exact all day.
- `δ → −δ` at `L = 0`: the curve mirrors in `Y`; the formula mirrors with it.

Where it fails:

- Near sunrise/sunset the true hyperbola runs to infinity roughly linearly,
  while the parabola grows only as `X²`. Errors explode in the last hour or
  two of daylight; do not use it to predict a shadow near the horizon.
- Above the polar circle (`L + δ > 90°`) the true curve is an ellipse
  (midnight sun). Near noon it is still usable; near midnight it fails badly.
- In the tropics with `δ > L` the noon shadow points south and the curve
  bends the other way. The vertex and curvature are still right, but the
  error grows faster on the side approaching sunset.

Error check: relative error `|Y_par − Y| / √(X²+Y²)` in percent, from the
exact circular-orbit geometry. At 2 h from noon (`H = 30°`):

| δ \ L | 0° | 30° | 45° | 60° |
|---|---|---|---|---|
| 0° | 0.00 | 0.00 | 0.00 | 0.00 |
| +5° | 0.18 | 0.15 | 0.13 | 0.13 |
| +10° | 0.34 | 0.27 | 0.22 | 0.17 |
| +15° | 0.49 | 0.37 | 0.26 | 0.17 |
| +20° | 0.61 | 0.45 | 0.29 | 0.13 |
| +23.45° | 0.68 | 0.48 | 0.29 | 0.09 |
| −5° | 0.18 | 0.17 | 0.20 | 0.32 |
| −10° | 0.34 | 0.38 | 0.52 | 1.09 |
| −15° | 0.49 | 0.64 | 1.04 | 3.22 |
| −20° | 0.61 | 0.98 | 1.97 | 11.57 |
| −23.45° | 0.68 | 1.28 | 3.08 | 43.92 |

At 4 h from noon (`H = 60°`):

| δ \ L | 0° | 30° | 45° | 60° |
|---|---|---|---|---|
| 0° | 0.00 | 0.00 | 0.00 | 0.00 |
| +5° | 2.51 | 2.35 | 2.42 | 2.61 |
| +10° | 4.99 | 3.96 | 3.60 | 3.12 |
| +15° | 7.39 | 4.99 | 4.04 | 2.78 |
| +20° | 9.69 | 5.56 | 3.99 | 2.02 |
| +23.45° | 11.20 | 5.72 | 3.74 | 1.38 |
| −5° | 2.51 | 3.36 | 4.65 | 8.62 |
| −10° | 4.99 | 8.21 | 13.90 | 42.12 |
| −15° | 7.39 | 15.44 | 34.59 | 492.51 |
| −20° | 9.69 | 26.85 | 95.71 | — |
| −23.45° | 11.20 | 39.17 | 269.23 | — |

Dashes mark cases where the sun is below the horizon at 4 h from noon
(polar-night geometry), so the comparison is not meaningful. The table is
the same geometry used in `shadow_simulator.ipynb`.

Reading the table:

- Equinox: exact at every latitude and hour.
- Sun north (`δ > 0`): error grows toward the equator and toward the
  solstice; at `δ = 23.45°` it is about 11% at the equator at 4 h from noon,
  5.7% at `L = 30°`, 3.7% at `L = 45°`, and 1.4% at `L = 60°`.
- Sun south (`δ < 0`): the error grows toward high northern latitudes,
  because the noon shadow is long and the true curve steepens toward
  sunset. At `L = 60°`, `δ = −10°` already gives about 42% at 4 h from noon;
  the parabola is a noon-only aid there.
- Rule of thumb: within 2 h of noon the error is under ~1% at most
  latitudes, except when sunset is within ~15° (high latitude, sun south).
  Within 1 h it is safe almost everywhere except very close to the polar
  circle.
- Symmetry: replacing `(L, δ)` by `(−L, −δ)` mirrors the curve in the E–W
  axis, so the error magnitudes in this table also cover southern latitudes.

Practical use: this is a memory and estimate formula, not a replacement for
the exact 5-line method. It tells you the shape and the noon vertex; use
steps 2–4 when you need the actual shadow position.

---

# Part 3 — Reference

## Anchors

| Fact | Value |
|---|---|
| t = 0 | rot = 0 — noon shadow IS the N–S line |
| Noon shadow length | `tan(L − δ)·h`, signed: north if positive (δ<L), south if negative |
| Sunrise/sunset at equator | rot = 90 − D |
| Sunrise offset from due east | `sin(ΔA) = sin D / cos L` (= D at equator; 39° at L=51 Dec) |
| Day's zenith-distance range | L − D (noon) to L + D (midnight); polar day iff L + D > 90 |
| Noon azimuth rate | `15·cos δ / sin(L − δ)` °/h — infinite when the sun passes overhead (L = δ, tropics only) |
| Noon shadow bearing B₀ | 0° if δ < L (shadow north), 180° if δ > L (shadow south); undefined at δ = L |
| Parabola vertex | `(X, Y) = (0, tan(L − δ))` per unit pole; curvature `d²Y/dX² = −tan δ` |

## Inverse problems

**Date from a shadow** (equator, one reading):

```
D = atan( sqrt(R^2 - X0^2) / sqrt(1 + X0^2) )
hand form (small D):  D ≈ 57.3 x sqrt(R^2 - X0^2) / sqrt(1 + X0^2)
then e from the Step 1 table; sign of the north reach gives the season
(tip north = sun south = Sep-Mar half at the equator)
```

Noon-only version at Singapore: `D ≈ 57.3·R_noon − 1.35`.

**Latitude from one noon reading** (date known):

```
z = atan(R_noon)              (zenith distance; hand: z = 57.3 x R_noon if R < 0.4)
noon shadow NORTH (sun south):  L = D_signed + z
noon shadow SOUTH (sun north):  L = D_signed - z
D_signed: + in Mar->Sep, - in Sep->Mar
```

Check: SG Oct 14, R_noon = 0.18 → z = 10.2, shadow north → L = −8.8 + 10.2 = +1.4° ✓.

**Time from the shadow direction** (equator, D known):

```
|H| = asin( tan D / tan(dev) ),  dev = angle of shadow off the E-W line
```

## Limits and failure modes

| Situation | Verdict |
|---|---|
| Sun < 5° altitude | shadow too long/soft — skip |
| Within ~15 min of solar noon | don't compute — read the shadow as the meridian |
| ±30 min of an equinox noon | rot swings ~9°/min of clock — avoid |
| Sun near zenith (L ≈ δ, tropics) | direction ill-defined, rate infinite — use two-mark chord or wait |
| Linear bearing near δ ≈ L | noon azimuth rate diverges; bearing undefined when the noon sun is overhead |
| Parabola near sunrise/sunset | true hyperbola runs to infinity roughly linearly; parabola grows as X² — error exceeds 100%, don't use |
| Parabola above the polar circle | true curve is an ellipse; usable near noon, fails near midnight |
| Arctic, \|t\| ≥ 6 h | X₀ = tan(15t) diverges at ±6 h — table ends at 5.5 h |
| Total expected error, good practice | **±2° typical** |

## Distance from angles

```text
1° latitude  ≈ 111 km   (mean; about 110.6–111.7 km)
1° longitude ≈ 111 * cos(latitude) km

km north/south = Δlatitude * 111
km east/west   = Δlongitude * 111 * cos(latitude)

Δlatitude  = km / 111
Δlongitude = km / (111 * cos(latitude))
```

| latitude | 1° longitude |
|---:|---:|
| 0° | 111 km |
| 30° | 96 km |
| 45° | 78.5 km |
| 60° | 55.5 km |

## Equation of time (EoT)

Mean solar noon:

```text
mean_noon = 12:00 + 4 min/° × (standard_meridian − longitude)
```

Full EoT approximation:

```text
B = 360 × (N − 81) / 364
EoT = 9.87 sin(2B) − 7.53 cos(B) − 1.5 sin(B)   minutes
```

Actual clock noon:

```text
clock_noon = mean_noon − EoT
```

`N` = day of year (`Jan 1 = 1`). `longitude`: `+` east, `−` west. `standard_meridian = 15 × UTC offset`.
Positive `EoT` means the sundial is ahead of mean time; subtract it. Add `1 h` if daylight saving is active.

Approximation error is about `±0.5 min`. EoT is zero near Apr 15, Jun 13, Sep 1, and Dec 25; it reaches about `+16 min` in early November and `−14 min` in mid-February.

Example — São Paulo, 2026-11-29: `longitude = −46.633°`, UTC−3, `N = 333`.
`mean_noon = 12:06:32`; `EoT ≈ +10.6 min`; `clock_noon ≈ 11:55:56`.
