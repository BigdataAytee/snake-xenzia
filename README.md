# snake-xenzia

A classic Nokia-style Snake game in a single self-contained `index.html` —
embedded CSS and JavaScript, no external dependencies and no build step.

## Running it

Open `index.html` in any browser. That's the whole setup.

## Playing

- **Arrow keys** or **WASD** to steer
- Eat the food to grow and score; each pellet speeds the snake up slightly
- The walls are solid — hitting an edge ends the game, same as hitting your own tail
- **Enter** or the restart button starts a new run
- High score is kept for the session only

## Tweaking it

The config constants sit at the top of the `<script>` block:

| Constant | Effect |
| :-- | :-- |
| `GRID_SIZE` | Pixel size of one cell |
| `GRID_WIDTH`, `GRID_HEIGHT` | Board dimensions in cells |
| `INITIAL_SPEED_MS` | Starting tick length; larger is slower |
| `SPEED_INCREMENT` | Milliseconds shaved off the tick per pellet |
| `MIN_SPEED_MS` | Speed floor, so it never becomes unplayable |
| `COLORS` | The palette |

## Deployment

`vercel.json` pins the project to a static deployment: no framework, no
install step, and a build that copies `index.html` into `public/`, which is
served as the output directory. `index.html` stays at the repository root so
it can still be opened directly from disk.
