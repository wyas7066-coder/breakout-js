# breakout-js

A classic **Breakout** clone in a single HTML file — vanilla JavaScript and the Canvas API, no frameworks, no build step.

## Play

Open `index.html` in any modern browser. That's it.

Or serve it locally:

```bash
python -m http.server 8000
# then open http://localhost:8000
```

## Controls

| Input | Action |
|-------|--------|
| Mouse / touch drag | Move paddle |
| ← / → | Move paddle |
| Click / Space | Launch ball · restart after game over |
| P | Pause / resume |

## Features

- **5 levels** — higher levels add 2-hit armored bricks and a faster ball
- **Angle control** — where the ball hits the paddle decides the bounce angle, like the arcade original
- **Scoring** — 10 points per brick, 5 for chipping armor, 50-point level-clear bonus
- **Best score** persisted in `localStorage`
- **Frame-rate independent** physics (delta-time game loop)
- Works on desktop and mobile (touch controls)

## How it works

Everything lives in `index.html` (~300 lines):

- A `state` object holds the paddle, ball, bricks, and score.
- The game loop runs on `requestAnimationFrame`, normalizing movement by delta time so the speed is identical at 60 Hz and 144 Hz.
- Brick collisions compare X vs Y overlap depth to pick the bounce axis, which avoids the "ball tunnels through corners" glitch naive AABB checks have.

## License

MIT
