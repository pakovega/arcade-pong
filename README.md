# Arcade Pong

[![tests](https://github.com/bob-harris/arcade-pong/actions/workflows/tests.yml/badge.svg)](https://github.com/bob-harris/arcade-pong/actions/workflows/tests.yml)

![Arcade Pong](https://github.com/bob-harris/arcade-pong/blob/main/arcade_creenshot.png)

Classic Pong for one or two local players, built with Python's standard
`turtle` module. The first player to reach **7 points** wins. The project keeps
the game rules separate from the graphics so the logic can be tested without
opening a window.

**Documentación en español:** [EXPLICACION.md](EXPLICACION.md) · [PDF](EXPLICACION.pdf) · [Guion de exposición](GUION.md) · [PDF](GUION.pdf)

## Run it

```bash
python3 pong.py
```

Requires **Python 3.10+** with Tkinter. Tkinter ships with the official Python
installers on macOS and Windows. On Linux you may need to install your
distribution's `python3-tk` package.

## Controls

| Player | Move up | Move down |
| --- | --- | --- |
| Left | `W` | `S` |
| Right | `↑` | `↓` |
| Right (CPU mode) | automatic | automatic |

| Key | Action |
| --- | --- |
| `Space` | Pause / continue |
| `R` | Restart the match |
| `C` | Switch the right paddle between human and CPU |

## Rules

- The ball bounces off the top and bottom walls.
- Hitting a paddle reverses the ball horizontally and adds spin depending on
  where it hit: the centre sends it straight, the edges send it diagonally.
- A point is scored when the ball passes the opposite side.
- The first player to 7 points wins. Press `R` to play again.
- Press `C` to let the computer control the right paddle. The CPU starts
  reacting only when the ball enters its half, returns to the centre while the
  ball is going away, and moves slower than a human paddle, so angled shots can
  beat it.
- The longest rally is saved in `best_score.json` and survives restarts.

## Project structure

```text
arcade_pong/
├── game_logic.py       # pure rules: paddles, ball, collisions, score
├── ai.py               # computer opponent for the right paddle
├── pong.py             # turtle window, drawing, keyboard and game loop
├── storage.py          # validated JSON record with atomic writes
├── test_game_logic.py  # pytest suite for the logic and storage
├── test_ai.py          # pytest suite for the CPU opponent
├── EXPLICACION.md      # Spanish technical explanation for the portfolio
├── EXPLICACION.pdf     # printable version of the explanation
├── GUION.md            # two-minute presentation script
├── GUION.pdf           # printable presentation script
├── screenshot.jpg      # screenshot of the game
├── pyproject.toml
├── requirements.txt
└── .github/workflows/tests.yml
```

## Design decisions

- **No third-party runtime dependencies.** Everything uses the Python standard
  library: `turtle`, `dataclasses`, `json`, `pathlib` and `os`.
- **The rules know nothing about `turtle`.** `game_logic.py` can be imported in
  a terminal, so the tests run headless in GitHub Actions.
- **Collision detection** compares the ball's bounding box with each paddle's
  coordinates instead of relying on pixel colours.
- **Frame loop with `screen.ontimer`.** No `while True` blocking the Tkinter
  event loop, so key presses and window events keep working.
- **Atomic saves.** The record is written to a temporary file and renamed with
  `os.replace`, so an interruption cannot leave a half-written JSON.
- **Input state instead of key repeat.** Held keys are tracked in a set and
  applied every frame, which feels smoother than depending on the operating
  system's repeat rate.
- **The CPU plays fair.** It reacts late, has a dead zone and moves slower than
  a human paddle, so it is a challenge rather than an unbeatable wall.

## Tests

```bash
pip install -r requirements.txt
pytest -q
```

The suite covers paddle bounds, collisions, spin, wall bounces, scoring, the
winning condition, match resets, the CPU opponent and the record storage. CI
runs it on Python 3.10, 3.11 and 3.12 for every push and pull request.

## Possible next steps

- Difficulty levels for the CPU.
- Sound effects and a start menu.
- Power-ups or a two-ball mode.
- An online leaderboard (this would need a backend and an external API).
