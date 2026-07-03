---
name: verify
description: Build/launch/drive recipe for verifying the Alien Invasion single-file HTML game end-to-end with Playwright.
---

# Verifying Alien Invasion

The whole app is `index.html` — no build, no server, no dependencies.
Load it via `file://` in headless Chromium and drive it with keyboard/mouse.

## Launch

```js
const { chromium } = require('playwright');           // run with NODE_PATH=$(npm root -g)
const browser = await chromium.launch();               // PLAYWRIGHT_BROWSERS_PATH is preconfigured
const page = await browser.newPage({ viewport: { width: 1100, height: 810 } });
await page.goto('file:///home/user/AVasion/index.html');
```

Viewport ≥ 1100×810 keeps the 1000×700 canvas at natural size, so canvas
coordinates map 1:1 (after offsetting by the canvas bounding box).

## Test handle

The page exposes `window.__game` for reading state (don't drive through it —
use real keys/clicks):

```js
window.__game.game      // { state, score, level, shipsLeft, highScores, ... }
window.__game.settings  // { difficulty, alienSpeed, alienPoints, ... }
window.__game.aliens    // live alien objects (mutable — handy to force collisions)
window.__game.bullets   // bullets on screen
window.__game.ship      // { x, y, ... }
```

States: `menu | playing | paused | shipHit | gameover`.

## Flows worth driving

- Menu → click a difficulty button (buttons: 460×78, centered, first at y=320,
  spaced 100px) or press `1`/`2`/`3`; assert `state === 'playing'` and
  `settings.difficulty`.
- Movement: hold ArrowRight, assert `ship.x` grows.
- Firing/scoring: press Space repeatedly (~120ms apart), wait for `score > 0`
  and live-alien count to drop. Bullet cap: hammer Space 8×, assert ≤3 bullets.
- Ship hit: teleport a live alien onto the ship
  (`a.x = ship.x - 20; a.y = ship.y - 15`), assert `shipsLeft` drops and state
  goes `shipHit` (≈1s) then back to `playing`. Repeat 3× for `gameover`.
- Level up: kill all but one alien via `a.alive = false`, shoot the last one
  for real; assert `level === 2`, `alienSpeed` up, `alienPoints` up.
- Persistence: high scores live in `localStorage['alienInvasion.highScores']`
  keyed per difficulty; survive `page.reload()`.

## Gotchas

- Collect `pageerror` and console `error` events for the whole run.
- After a ship hit there's a ~1s (60-frame) freeze before play resumes —
  wait ≥1.3s before the next action.
- Sound is WebAudio-only; headless Chromium may keep the AudioContext
  suspended. Harmless — everything is wrapped in try/catch and `M` mutes.

A complete working driver covering all of the above lived at
`scratchpad/verify.js` in the session that created this skill; rebuilding it
from this recipe takes ~5 minutes.
