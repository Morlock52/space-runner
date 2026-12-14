# Space Runner

A fast, minimalist space endless runner. One HTML file, no build step, no dependencies. Plays on desktop and phones.

**Play:** https://morlock52.github.io/space-runner/

![Gameplay](screenshot.png)

## How to play
Pilot a small ship down an asteroid corridor. Dodge rocks and enemy fire, **graze** hazards for bonus points, and collect energy orbs.

- **Graze (near miss):** skim past a hazard without touching it for a slow-mo flash and a bonus. Chain grazes within ~2.6s for a growing multiplier.
- **Orbs:** +10 each, and they pull toward you. Collect 8 to charge a **shield** that absorbs one hit (and blasts nearby debris).
- **Waves:** every 16s the wave rises: speed climbs, gaps tighten, rows get denser. From wave 3, enemy drones telegraph a red line, then fire. From wave 6 they fire 3-bolt volleys.
- One life. High score is saved in your browser (localStorage).

## Controls
| | Keyboard | Touch / mouse |
|---|---|---|
| Steer | `←` `→` or `A` `D` | Drag anywhere (ship follows your finger), or press-and-hold the left / right half of the screen |
| Start / retry | `Space` / `Enter` | Tap |
| Pause | `P` / `Esc` (also auto-pauses when the tab loses focus) | Pause button |
| Mute | `M` | Speaker button |

Sound is synthesized with the Web Audio API (no audio files) and unlocks on your first input.

## Run locally
Open `index.html` in a browser, or `npx serve .`.

## Deploy
Static file. GitHub Pages: Settings → Pages → Deploy from `main` / root.

## License
MIT
