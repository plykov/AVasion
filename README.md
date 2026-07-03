# Alien Invasion

A local, zero-dependency remake of the classic **Alien Invasion** game from
Eric Matthes' *Python Crash Course*, rebuilt as a single self-contained HTML
file. No installs, no servers, no network — everything runs entirely on your
machine.

## Play

Open `index.html` in any modern browser (double-click it, or drag it into a
browser window). That's it.

## Controls

| Key | Action |
| --- | --- |
| ← / → | Move ship |
| Space | Fire (max 3 bullets on screen) |
| ↑ / ↓, Enter, or mouse | Choose difficulty on the menu |
| 1 / 2 / 3 | Quick-start Easy / Medium / Hard |
| P | Pause / resume |
| M | Mute / unmute |
| Q | Quit to menu |

## Gameplay (faithful to the original)

- You pilot a ship at the bottom of the screen; a fleet of aliens sweeps
  sideways and drops toward you, reversing at the screen edges.
- Clear the fleet to advance a level — each level the fleet moves faster and
  each alien is worth 1.5× more points.
- An alien touching your ship or reaching the bottom costs you a ship.
  You have **3 ships** per game.
- High scores are saved locally (browser `localStorage`), tracked separately
  per difficulty.

## Difficulty levels

The Chapter 14 exercise from the book, built in:

| | Easy | Medium | Hard |
| --- | --- | --- | --- |
| Alien speed | slow | classic | fast |
| Fleet rows | 3 | 4 | 5 |
| Fleet drop distance | small | medium | large |
| Speed-up per level | ×1.10 | ×1.18 | ×1.28 |
