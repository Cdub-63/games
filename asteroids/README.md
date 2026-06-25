# Asteroids

Classic Asteroids clone built with pygame. Asteroids split into smaller pieces on hit; the game ends when the player collides with one.

## Stack

- **Language:** Python 3.13
- **Dependencies:** `pygame` (managed via `uv`)

## Run

```bash
uv run main.py
```

## Controls

| Key | Action |
|-----|--------|
| Left / Right arrow | Rotate |
| Up arrow | Thrust |
| Space | Shoot |

## Architecture

All game objects extend `CircleShape` (position, velocity, radius, collision detection):

```
circleshape.py   — base class: position, velocity, draw, collides_with
player.py        — triangle ship; rotate, move, shoot with cooldown
asteroid.py      — circle; split() spawns two smaller asteroids
asteroidfield.py — spawns asteroids at random screen edges on a timer
shot.py          — bullet; killed on asteroid hit or leaving screen
main.py          — game loop: update → collision check → draw
logger.py        — appends game state to game_state.jsonl, events to game_events.jsonl
constants.py     — all magic numbers in one place
```

**Asteroid sizes:** 3 kinds — large (radius 60) splits into 2 medium (radius 40), medium splits into 2 small (radius 20), small is destroyed.

## Observability

Each frame logs to `game_state.jsonl`; key events (asteroid shot, player hit) log to `game_events.jsonl`. Useful for replaying or analyzing a run.

## k8s deployment notes

Asteroids requires a display — it's a desktop app, not a server. Deploying to k3s would need a virtual framebuffer (Xvfb) or a VNC/noVNC container (similar to how `sparrow-webtop` runs on Start9). Not a natural k8s workload unless wrapping it in a web desktop container.
