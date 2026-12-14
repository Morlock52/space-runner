# Space Runner v3.0 — balance sheet

All numbers live in one place in `index.html`: the `ENEMIES`, `PLAYER`, `CURVE`, `TREE` and `TIERS` constants.

## Player

| Stat | Value |
|---|---|
| Hull HP | 100 (upgradeable to 175) |
| Shield | absorb layer, capacity 30 (upgradeable to 90). 10 orbs charge it to full; absorbs damage before hull |
| Standard shot | auto-fire twin cannons, one volley every 0.25 s (4 volleys/s). **Each bullet deals 1**; both bullets of a volley can hit one target, so a volley can deal up to 2 |
| Shot speed | 34 units/s upward |
| Hit grace | 0.8 s invulnerability after taking damage |
| Tutorial cushion | during the first 30 s a hit can never take hull below 25 HP, so dying is impossible |
| Graze window | 0.38 (edge gap). Graze bonus = 25 × streak; streak cap x6 (upgradeable to x10); chain window 2.0 s |

Damage taken is shown as a floating number, split between shield and hull in the per-run log, listed on the game-over screen, and printed to the console with `?debug`.

## Enemy design sheet

Damage at wave *w* = `round(base × (1 + 0.05 × (w − 1)))`. Hits to kill = bullets of the standard shot (1 damage each) needed at base shot damage.

| Enemy | Tier | Spawn pattern | First wave | Entry timing | HP | Hits to kill (bullet / volley) | Contact dmg (w1) | Projectile dmg (w1) | Scaling | Reward |
|---|---|---|---|---|---|---|---|---|---|---|
| Small debris | T1 | Horizon, in free lanes between rows, away from the gap path | 1 (chance 0 in wave 1, 0.25 wave 2, up to 0.85) | with the mid-row slot | 1 | 1 / 1 | 15 | – | +5%/wave | 10 pts |
| Asteroid | T2 | Horizon, in rows built around one always-reachable safe gap; authored templates (walls, gate, stagger) mixed with procedural rows | 1 | one row every 1.15 s (wave 1) down to 0.42 s | 3 | 3 / 2 | 25 | – | +5%/wave | 20 pts |
| Armored asteroid | T4 | Horizon, inside a row, off the safe gap, max one per row; breaks into 2 debris when shot apart | 4 | chance 0.18/row at wave 4 up to 0.40 | 10 | 10 / 5 | 40 | – | +5%/wave | 60 pts + 1 orb |
| Drone | T3 | Horizon, top centre; tracks the ship, locks with a red line, fires, leaves | 2 | every max(1.6, 5.0 − 0.35·wave) s + 0–1.2 s; a second drone 50% of the time from wave 6 | 2 | 2 / 1 | 15 | 20 (bolt) | +5%/wave | 50 pts + 1 orb |
| Charger | T3 | Behind the player: red marker at the bottom edge for 1.0 s (+ sensor bonus), then rushes up the marked lane | 3 | every max(3.0, 7.5 − 0.4·wave) s + 0–1.5 s | 2 | 2 / 1 | 30 | – | +5%/wave | 40 pts |
| Mine | T2 | Side edges: slides in horizontally, stops in a lane, pulses, drifts down slowly | 3 | every max(2.6, 6.5 − 0.35·wave) s + 0–1.5 s | 1 | 1 / 1 | 20 | – | +5%/wave | 30 pts + 1 orb |
| Turret | T4 | Side edges: parks on the left/right rail, telegraphs 0.8 s (+ sensor bonus) with an aim line, fires a horizontal bolt every ~3.2 s, drifts down | 5 | every max(4.0, 9 − 0.4·wave) s + 0–2 s | 6 | 6 / 3 | 20 | 15 (bolt) | +5%/wave | 70 pts + 1 orb |

Drone fire: 1 bolt, or 3 bolts (spread) from wave 4. Enemy bolts can be shot down by player fire.

Damage examples (contact): asteroid 25 (w1), 26 (w2), 29 (w4), 34 (w8), 39 (w12). Armored asteroid 40 / 46 / 54 / 62 at waves 1 / 4 / 8 / 12.

Power tiers: T1 = small, slow, harmless-ish; T2 = standard obstacle; T3 = fast or aggressive, telegraphed; T4 = big HP or ranged, needs shooting or careful dodging.

## Wave curve (v2 → v3)

| | v2 | v3 |
|---|---|---|
| Wave length | 12 s | 15 s |
| Start speed | 8.5 | 6.0 (wave 1), 7.2 (wave 2), 8.5 (wave 3) |
| Gap half-width, wave 1 | 1.7 | 2.9 |
| Gap half-width, wave 3 | ~1.5 | 1.7 |
| Row interval, wave 1 | 0.78 s | 1.15 s |
| Rock density, wave 1 | 0.78 | 0.42 |
| Drones from | wave 2 | wave 2 |
| Death model | one hit | 100 HP hull + shield |
| First 30 s | lethal | death impossible (hull floor 25) |

From wave 3 the curve converges on v2 values (gap 1.7 at wave 3 falling to 0.85, density up to 0.95).

## Progression tree

Orbs collected are banked across runs (localStorage `spaceRunner.bank`). Tiers unlock by **best survival time in one run**: Tier 1 always, Tier 2 at 45 s, Tier 3 at 90 s. A node also needs the previous node in its branch. Reset refunds all spent orbs.

| Branch | Node | Tier | Cost (orbs) | Effect | Requires |
|---|---|---|---|---|---|
| Hull | Hull I | 1 | 15 | Hull +20 (100 → 120) | – |
| Hull | Hull II | 2 | 40 | Hull +25 (→ 145) | Hull I |
| Hull | Hull III | 3 | 90 | Hull +30 (→ 175) | Hull II |
| Shield | Shield I | 1 | 15 | Capacity +15 (30 → 45) | – |
| Shield | Shield II | 2 | 40 | Capacity +20 (→ 65) | Shield I |
| Shield | Shield III | 3 | 90 | Capacity +25 (→ 90) | Shield II |
| Graze | Graze I | 1 | 20 | Multiplier ceiling x6 → x7 | – |
| Graze | Graze II | 2 | 50 | Ceiling x7 → x8 | Graze I |
| Graze | Graze III | 3 | 100 | Ceiling x8 → x10 | Graze II |
| Engine | Limiter I | 1 | 20 | Speed cap −1.5 (24 → 22.5) | – |
| Engine | Limiter II | 2 | 50 | Speed cap −1.5 (→ 21) | Limiter I |
| Engine | Limiter III | 3 | 100 | Speed cap −1.5 (→ 19.5) | Limiter II |
| Sensors | Sensors I | 1 | 20 | Enemy warning +0.20 s | – |
| Sensors | Sensors II | 2 | 45 | Enemy warning +0.20 s | Sensors I |
| Sensors | Sensors III | 3 | 90 | Enemy warning +0.25 s | Sensors II |
| Weapons | Cannon I | 1 | 20 | Shot damage 1 → 2 | – |
| Weapons | Cannon II | 2 | 50 | Fire rate +25% (4 → 5 volleys/s) | Cannon I |
| Weapons | Cannon III | 3 | 110 | Shot damage 2 → 3 | Cannon II |

Open the tree with the **UPGRADES** button on the start and game-over screens (or **U**). Tap a node to inspect, tap again (or BUY) to purchase. Works with mouse and touch.
