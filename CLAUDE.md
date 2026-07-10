# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A dependency-free clone of the arcade game **Asteroids**, written in vanilla ES6 on an HTML5 canvas. There is no build step, no bundler, no package manager, and no tests. The entire game lives in `game.js` (~420 lines); `index.html` sets up the canvas and loads the script.

## Running

Open `index.html` directly in a browser, or serve the directory:

```bash
npx serve .
```

There is nothing to build, lint, or test — refresh the browser to see changes.

## Architecture

The game is a single procedural game loop over a handful of entity classes. Everything is coordinated through module-level mutable globals in `game.js`.

- **Fixed canvas** of `W`×`H` (800×600), matching the `<canvas>` dimensions in `index.html`. These are compile-time constants referenced throughout — changing the game size means changing both places.
- **Game loop** (`loop`): `requestAnimationFrame`-driven, computes a delta time `dt` in **seconds** (clamped to 0.05 to survive tab-switch stalls), then calls `update(dt)` and `draw()`. All motion is `dt`-scaled, so speeds/accelerations in the code are in units per second (e.g. `THRUST = 260` px/s²).
- **Entity classes** (`Ship`, `Asteroid`, `Bullet`, `Particle`): each owns `update(dt)` and `draw()`, plus a `dead` flag. Dead entities are filtered out of their arrays each frame. `ctx` and the constants are read directly from module scope — entities are not passed a context.
- **State machine** (`state` global): `'playing' | 'dead' | 'gameover'`. `update()` branches on it at the top; `'dead'` is a brief respawn pause (`deadTimer`), `'gameover'` waits for Space to call `initGame()`.
- **Input**: two global maps, `keys` (held) and `justPressed`. `pressed(code)` is edge-triggered — it consumes the just-pressed flag, so call it exactly once per frame per key (used for Space to fire / restart).

### Key mechanics to preserve when editing

- **Toroidal wrapping**: all positions pass through `wrap(v, max)`. Any new moving entity must wrap too.
- **Asteroid sizing** is index-based: `RADII`, `SPEEDS`, `POINTS` are arrays indexed by `size` (1=small, 2=medium, 3=large; index 0 unused). `split()` spawns two asteroids one size smaller until size 1.
- **Collision** is circle-distance via `dist()`. Ship-vs-asteroid uses a forgiving `0.82` radius multiplier; ship ignores collisions while `invincible > 0` (3s after respawn, shown as a blink in `Ship.draw`).
- **Level progression**: when `asteroids.length === 0`, `nextLevel()` runs and spawns `3 + level` large asteroids. `spawnAsteroids` keeps a `SAFE_DIST` clear around the center so the ship isn't spawned onto an asteroid.

## Notes

- `README.md` is in Spanish and describes power-ups and a "shooting star" asteroid type that were **removed** (see commit `13e713f`) — the code is the source of truth, not the README.
- Code comments and the README are written in Spanish; match that when editing existing code.
