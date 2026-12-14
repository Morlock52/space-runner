# Space Runner

A minimalist 2.5D space endless runner. One HTML file, Canvas 2D, no build step, no dependencies. Plays on desktop and phones.

**Play:** https://morlock52.github.io/space-runner/

![Gameplay (desktop)](screenshot.png)
![Gameplay (phone)](screenshot-mobile.png)
![Upgrade tree](screenshot-tree.png)

## How to play
Pilot a small ship down an asteroid corridor. Dodge rocks and enemy fire, **graze** hazards for bonuses, collect energy orbs, and let the auto-fire chip away at enemies. Dodging comes first; shooting is secondary.

- **Hull:** 100 HP. Hits deal damage instead of killing outright; floating numbers show how much. The game-over screen shows a damage breakdown by source.
- **Shield:** an absorb layer (capacity 30). Every 10 orbs charge it to full.
- **Graze (near miss):** skim past a hazard for slow-mo, a flash and a bonus. Chained grazes raise the multiplier (ceiling x6, upgradeable).
- **Waves:** a new wave every 15 s. Wave 1 is a gentle warm-up, wave 2 is the first real test. The first 30 s show tutorial prompts and cannot kill you (hull never drops below 25).
- **Enemies:** debris, asteroids, drones, and later armored asteroids, chargers (from behind, with a warning marker), mines (from the sides) and turrets (from the rails). Full numbers: [BALANCE.md](BALANCE.md).
- **Upgrades:** orbs are banked across runs. Spend them in the **UPGRADES** tree (start or game-over screen, or press U). Tier 2 unlocks after a best run of 45 s, Tier 3 after 90 s.
- High score and best time are saved in your browser (localStorage).

## Controls
| | Keyboard | Touch / mouse |
|---|---|---|
| Steer | `←` `→` or `A` `D` | Drag anywhere, or press-and-hold the left / right half of the screen |
| Fire | automatic | automatic |
| Start / retry | `Space` / `Enter` | Tap |
| Upgrades | `U` (menu / game over) | UPGRADES button |
| Pause | `P` / `Esc` (also auto-pauses when the tab loses focus) | Pause button |
| Mute | `M` | Speaker button |

## Changes in v3.0
- Hull HP and shield absorb layer replace one-hit death; explicit damage per enemy type with +5% per wave; damage log and game-over breakdown.
- Auto-fire standard shot; enemies have HP and hits-to-kill.
- New enemies: armored asteroid, charger, mine, turret.
- Gentler wave 1, tutorial prompts, no death in the first 30 s.
- Upgrade tree with banked orbs, tier gates, reset.
- See [BALANCE.md](BALANCE.md) for the full tables and the v2 → v3 comparison.

## Run locally
Open `index.html` in a browser, or `npx serve .`. Add `?debug` to the URL to expose test hooks and damage logging.

## License
MIT
