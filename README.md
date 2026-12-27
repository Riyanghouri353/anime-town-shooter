# Sunset Lane: Bot Defense

A playable Three.js fighting/shooter game built for Riyan. Rogue robots invade
the anime shopping lane at dusk — you are the defender man with a gun. Survive
the waves, protect the clock tower, and watch your HP.

**Play:** https://anime-town-shooter.vercel.app

## How to play

- **Desktop:** WASD / arrow keys move · drag mouse to aim · hold click to shoot · `R` reload · `P`/`Esc` pause
- **Phone:** left joystick move · drag right side to aim · **FIRE** button · **RELOAD** button

## Systems

- **Player HP:** 100 HP bar + numeric HUD, red damage vignette, low-HP pulse.
  No auto-regen — destroyed bots sometimes drop ❤️ health pickups (+30 HP).
- **Gun:** 12-round magazine, infinite reserve, 1.4s reload with progress bar,
  muzzle flash, recoil, tracers, hit sparks, crosshair spread, hitmarkers
  (white = hit, red = kill). Body hit 12 dmg, **headshot (glowing red eye) 30 dmg** + bonus score.
- **Bots (each with floating HP bar):**
  - 🤖 **Walker** — 40 HP, walks at you, melee smash (10 dmg)
  - 🛸 **Drone** — 24 HP, flies, strafes, shoots energy bolts (6 dmg) from wave 2
  - 🦾 **Brute** — 150 HP, big and slow, heavy smash (20 dmg) from wave 3
- **Waves:** escalating count, bot HP and speed; wave banner, short break,
  wave-clear bonus score. Score + kill counter HUD.
- **Game over:** screen with wave reached, score, kills, and play-again.
- Robots spark and break apart — no gore. Mochi the cat watches from the bench.

## Tech

Single static `index.html`, Three.js 0.158 via CDN, 100% procedural geometry
and generated WebAudio sounds (no asset files). Arena reuses our own
[anime-town-prototype](https://github.com/Riyanghouri353/anime-town-prototype)
Sunset Lane street. All content original.
