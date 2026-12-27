# Sunset Lane: Bot Defense

A playable Three.js fighting/shooter game built for Riyan. Rogue robots invade
the anime shopping lane at dusk — you are the defender man with guns. Survive
the waves, protect the clock tower, watch your HP, and face boss **TITAN-9**
every 5th wave.

**Play:** https://anime-town-shooter.vercel.app

## How to play

- **Desktop:** WASD / arrow keys move · drag mouse to aim · hold click to shoot ·
  `R` reload · `Space` jump · `1–4` / `Q` / mouse wheel switch gun ·
  hold **right mouse** to zoom (sniper) · `P`/`Esc` pause
- **Phone:** left joystick move · drag right side to aim · **FIRE** ·
  **RELOAD** · **GUN ⟳** switch · **JUMP** · **AIM** zoom toggle

## Guns (unlock by wave)

| Gun | Unlock | Damage | Headshot (red eye/core) | Magazine | Reload | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 🔫 Rifle | Wave 1 | 12 | 30 | 12 | 1.4s | Balanced starter |
| 💨 SMG | Wave 2 | 7 | 16 | 30 | 1.2s | Very fast fire, more spread |
| 💥 Shotgun | Wave 3 | 9 × 7 pellets | 15/pellet | 6 | 2.2s | Huge close damage, big recoil |
| 🎯 Sniper | Wave 4 | 70 | 140 | 5 | 2.0s | Pierces up to 3 bots, right-mouse/AIM zoom |

Each gun has its own model, sound, tracer color, crosshair, ammo and reload
state. Locked guns show greyed in the HUD weapon slots. Infinite reserve ammo.

## Boss — ⚠️ TITAN-9 (every 5th wave)

Giant robot (900 HP, +400 each repeat) with a big top-of-screen HP bar.
No regular spawns during the boss — only his summoned drones.

- **Ground slam:** red warning ring, arms up — **jump** or run out (25 dmg)
- **Energy volley:** 5–7 bolts fanned at you (9 dmg each)
- **Charge rush:** leans in, then charges down the lane (20 dmg + knockback)
- **Summon drones:** at 75% / 50% / 25% HP
- **Enrage:** below 30% HP he glows red and attacks faster
- **Weak point:** glowing red eye/core takes headshot damage
- **Kill reward:** 2000+ score, slow-mo explosion, 2 ❤️ drops, all guns refilled

## Systems

- **Player HP:** 100 HP bar + numeric HUD, red damage vignette, low-HP pulse.
  No auto-regen — destroyed bots sometimes drop ❤️ health pickups (+30 HP).
- **Bots (each with floating HP bar):**
  - 🤖 **Walker** — 40 HP, walks at you, melee smash (10 dmg)
  - 🛸 **Drone** — 24 HP, flies, strafes, shoots energy bolts (6 dmg) from wave 2
  - 🦾 **Brute** — 150 HP, big and slow, heavy smash (20 dmg) from wave 3
  - ⚠️ **TITAN-9** — boss, see above
- **Waves:** escalating count, bot HP and speed; wave banner, short break,
  wave-clear bonus score. Score + kill counter HUD.
- **Game over:** screen with wave reached, score, kills, and play-again.
- Robots spark and break apart — no gore. Mochi the cat watches from the bench.

## Tech

Single static `index.html`, Three.js 0.158 via CDN, 100% procedural geometry
and generated WebAudio sounds (no asset files). Arena reuses our own
[anime-town-prototype](https://github.com/Riyanghouri353/anime-town-prototype)
Sunset Lane street. All content original.
