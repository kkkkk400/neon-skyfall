[![make.fun](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/kkkkk400/neon-skyfall/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/kkkkk400/neon-skyfall/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)

https://make.fun/bounty/best-flight-game-20261220-1200

# NEON SKYFALL — Flight Game

A complete, original, neon-future flight shooter that runs **offline in a desktop browser**.
No installs, no dependencies, no external assets — everything (graphics and sound) is
generated in code inside a single `index.html`.

## How to play

Open `index.html` in any modern desktop browser (Chrome, Edge, Firefox, Safari).
Press **Enter** or click to launch.

You pilot a silver-white interceptor defending a neon city against escalating waves of
hostile machines. Every 5th wave a capital ship arrives with radial bullet barrages.
Survive, chain combos, upgrade your weapons, and chase the best score.

## Controls

| Key | Action |
|---|---|
| WASD / Arrow keys | Move |
| Space / Z | Fire (hold) |
| Shift | Dash — brief invincibility, 1.5 s cooldown |
| P / Esc | Pause / resume |
| M | Mute / unmute |
| Enter / Click | Start / restart |

Touch is also supported: drag to steer (auto-fire while touching).

## Features

- **Three enemy types + boss**: diving drones, sine-weaving fighters, strafing gunships,
  and a three-phase capital ship with radial barrages, aimed shots, and drone launches.
- **Escalating waves**: more and tougher enemies each wave; difficulty scales continuously.
- **Combo system**: chain kills within 2.6 s to raise your score multiplier (up to ×5).
- **Power-up drops**: weapon upgrades (5 levels, up to a 5-way spread), energy shields,
  and hull repairs — drops magnetize toward your ship.
- **Impact feedback**: hit flashes, screen shake, shockwave rings, particle explosions,
  floating score text, slow-motion on capital-ship kills, and a warning sequence.
- **Synthesized audio**: all sound effects and the driving bass pulse are generated with
  WebAudio — no audio files needed.
- **Neon visuals**: parallax starfield, nebulae, drifting clouds, a scrolling neon city
  silhouette, glowing engine trails, and bloom-style glow throughout.
- **Full game flow**: menu, HUD (score, combo, wave, hull, dash, weapon, boss health),
  pause, game over with stats, instant restart, and a persistent best score.

## Tech

Single-file HTML5 Canvas + vanilla JavaScript. No libraries, no network requests,
works fully offline from a local file.
