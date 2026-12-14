# Space Runner

A fast, minimalist 2.5D space endless runner. One HTML file, Canvas 2D, no build step, no dependencies. Plays on desktop and phones.

**Play:** https://morlock52.github.io/space-runner/

![Gameplay (desktop)](screenshot.png)
![Gameplay (phone)](screenshot-mobile.png)

## How to play
Pilot a small ship down an asteroid corridor. Dodge rocks and enemy fire, **graze** hazards for bonuses, and collect energy orbs.

- **Graze (near miss):** skim past a hazard without touching it for a short slow-mo, a flash and a bonus. Chain grazes within 2s for a growing multiplier (**max x6**).
- **Orbs:** +10 each and they pull toward you. Collect **10** to charge a **shield** that absorbs one hit (and blasts nearby debris).
- **Waves:** the wave rises every 12s: speed climbs, gaps tighten, rows get denser. Enemy drones appear from **wave 2**: a red lock line, then a bolt. From wave 4 they fire 3-bolt volleys.
- Every row always has a reachable gap, even if you are at the far edge of the previous one.
- One life. High score is saved in your browser (localStorage).

## Controls
| | Keyboard | Touch / mouse |
|---|---|---|
| Steer | `←` `→` or `A` `D` | Drag anywhere (ship follows your finger), or press-and-hold the left / right half of the screen |
| Start / retry | `Space` / `Enter` | Tap |
| Pause | `P` / `Esc` (also auto-pauses when the tab loses focus) | Pause button |
| Mute | `M` | Speaker button |

Sound is synthesized with the Web Audio API (no audio files) and unlocks on your first input.

## Changes in v2.0
**Difficulty** (v1 -> v2)

| | v1 | v2 |
|---|---|---|
| Start speed / ramp / cap (units/s) | 6.5 / +0.10 per s / 18 | 8.5 / +0.18 per s / 24 |
| Wave length | 16 s | 12 s |
| Gap half-width (wave 1 -> floor) | 2.3 -> 1.15 | 1.7 -> 0.85 |
| Row interval (wave 1 -> floor) | 0.95 s -> 0.5 s | 0.78 s -> 0.40 s |
| Rock density (wave 1) | 0.59 | 0.78 (up to 0.95) |
| Mid-row debris | from wave 2, 20% | from wave 1, 48% (up to 95%) |
| Enemy drones start | wave 3 | wave 2 |
| Triple volleys / double drones | wave 6 / wave 8 | wave 4 / wave 6 |
| Drone telegraph (lock / fire) | 0.8 s / 1.1 s | 0.6 s / 0.95 s |
| Graze window | 0.60 | 0.38 |
| Graze multiplier cap / chain window | x8 / 2.6 s | x6 / 2.0 s |
| Orbs for a shield | 8 | 10 |
| Orb magnet radius | 1.7 | 1.3 |

**Visuals**
- Pseudo-3D corridor: rails and a floor grid converge toward a vanishing point, objects scale in from depth and fade in, atmospheric haze at the horizon.
- Three parallax star layers (they also shift with the ship) over two scrolling nebula layers.
- Shaded, lit ship (rim light, faceted hull, canopy highlight); rotating faceted asteroids lit from a fixed light.
- Additive glow on orbs, engine, bolts, shield; particle trails, graze sparks, pickup and explosion bursts, shockwave rings, amber graze vignette, tuned screen shake and a small zoom pulse.
- Performance: pooled particles (capped), pre-rendered sprites and background tile, no per-frame gradients, canvas pixel budget by quality, and **automatic quality reduction** if the frame time stays high.
- The `window.__runner` test hook is now only exposed with `?debug` in the URL.

## Run locally
Open `index.html` in a browser, or `npx serve .`.

## Deploy
Static file. GitHub Pages: Settings → Pages → Deploy from `main` / root.

## License
MIT
