# Arcade Pong — technical explanation

![Game screenshot](arcade_creenshot.png)

**Repository:** https://github.com/bob-harris/arcade-pong  
**Author:** franciscovega  
**Language:** Python 3.10+  
**Runtime dependencies:** none (standard library only)  
**Tests:** pytest + GitHub Actions

---

## 1. What the program does

This is a recreation of classic **Pong** for one or two players:

- Two paddles, one on each side.
- A ball that bounces off the top and bottom walls.
- Collision detection between the ball and the paddles.
- Score tracking and a win at **7 points**.
- Paddle spin: where the ball hits the paddle changes its vertical angle.
- Two-player mode and a CPU mode for the right paddle.
- Pause, restart, and a saved “best rally” record on disk.

The assignment asked for Pong built with `turtle`, paddle/ball collision
detection, and key bindings for the left and right players.

---

## 2. How to run it

```bash
python3 pong.py
```

Nothing needs to be installed to play. `turtle` ships with Python and uses
`tkinter` internally. On macOS and Windows, Tkinter comes with the official
Python installers. On Linux, you may need the system package `python3-tk`.

To run the tests:

```bash
pip install -r requirements.txt
pytest -q
```

---

## 3. Controls

| Key | Action |
| --- | --- |
| `W` / `S` | Move the left paddle up / down |
| `↑` / `↓` | Move the right paddle up / down |
| `Space` | Pause / continue |
| `R` | Restart the match |
| `C` | Toggle the right paddle between human and CPU |

---

## 4. Project structure

```text
arcade_pong/
├── game_logic.py       # pure rules: paddles, ball, collisions, score
├── ai.py               # computer opponent
├── pong.py             # turtle window, drawing, keyboard, game loop
├── storage.py          # JSON record with atomic writes
├── test_game_logic.py  # tests for logic and storage
├── test_ai.py          # tests for the CPU
├── EXPLANATION.md      # this document
├── arcade_creenshot.png  # game screenshot
├── requirements.txt
└── .github/workflows/tests.yml
```

The main design choice is that **`game_logic.py` does not import `turtle`**.
That makes the rules testable in a terminal and in GitHub Actions, where there
is no display.

---

## 5. Python tools used

### `turtle`

This is the library requested by the assignment. It is used to:

- Create the window with `turtle.Screen()`.
- Draw paddles and the ball with `turtle.Turtle()`.
- Set shape, colour and size with `shape()`, `color()` and `shapesize()`.
- Move objects with `goto(x, y)`.
- Draw the court and centre line with `pendown()`, `penup()`, `pensize()` and
  `goto()`.
- Write and clear the score and messages with `write()` and `clear()`.
- Listen for keyboard input with `listen()`, `onkeypress()` and `onkey()`.
- Schedule the next frame with `ontimer()`.
- Turn off automatic redraw with `tracer(0)` and update manually with
  `update()` for smooth animation.

Example from the project:

```python
self.screen = turtle.Screen()
self.screen.title("Arcade Pong")
self.screen.setup(WIDTH, HEIGHT)
self.screen.bgcolor("black")
self.screen.tracer(0)
```

### `tkinter`

`tkinter` is not imported directly, but `turtle` is built on top of it. That is
why the game gets a window, keyboard events and an event loop with no external
dependencies. It also means there is no need for `pygame` or any third-party
API.

### `dataclasses`

`@dataclass` is used to model the game objects clearly:

```python
@dataclass
class Paddle:
    x: float
    y: float = 0.0
```

`Paddle`, `Ball` and `GameState` are dataclasses. `field(default_factory=...)`
creates per-instance defaults so mutable objects are not shared:

```python
left: Paddle = field(default_factory=lambda: Paddle(LEFT_X))
right: Paddle = field(default_factory=lambda: Paddle(RIGHT_X))
```

### Object-oriented programming

The project uses classes, methods, properties and encapsulation:

- `Paddle`: position, edges (`left`, `right`, `top`, `bottom`) and movement.
- `Ball`: position and velocity.
- `GameState`: full match state, score, rally count and winner.
- `PongGame`: window, drawing, keyboard and main loop.

Properties compute paddle edges without duplicating data:

```python
@property
def left(self) -> float:
    return self.x - PADDLE_WIDTH / 2
```

### Type hints and `from __future__ import annotations`

Parameters and return values are annotated:

```python
def clamp(value: float, minimum: float, maximum: float) -> float:
    ...

def point_scored(ball: Ball) -> Optional[str]:
    ...
```

`from __future__ import annotations` keeps annotations flexible and avoids
evaluation issues.

### `typing.Optional`

`Optional` makes it explicit that a value may be absent:

```python
def point_scored(ball: Ball) -> Optional[str]:
```

The result is `"left"`, `"right"`, or `None` when the ball is still in play.

### `pathlib.Path`

`Path` locates and handles the record file in a cross-platform way:

```python
BEST_FILE = Path(__file__).resolve().with_name("best_score.json")
```

The code also uses `read_text()`, `write_text()` and `with_name()`.

### `json`

`json` saves and loads the record:

```python
data = json.loads(path.read_text(encoding="utf-8"))
...
json.dumps({"best_rally": value}, indent=2)
```

The value is validated before use: it must be a non-negative integer and must
not be a boolean, because in Python `True` is also an `int`.

### `os.replace`

The record is saved atomically:

```python
temporary = path.with_name(path.name + ".tmp")
temporary.write_text(json.dumps({"best_rally": value}, indent=2) + "\n",
                     encoding="utf-8")
os.replace(temporary, path)
```

The program writes a temporary file first, then replaces the target. If the
process is interrupted mid-write, the previous JSON file is not corrupted.

### Error handling

File and format errors are handled defensively:

```python
try:
    data = json.loads(path.read_text(encoding="utf-8"))
except (OSError, UnicodeDecodeError, json.JSONDecodeError):
    return 0
```

The code also raises `ValueError` for invalid sides or directions, which makes
bugs easier to catch in tests.

### `set`, `lambda` and callbacks

Pressed movement keys are tracked in a `set`:

```python
self.pressed: set[str] = set()
```

Key bindings use a `lambda` with a default argument to capture each key
correctly:

```python
self.screen.onkeypress(lambda key=key: self._press(key), key)
```

### f-strings

f-strings format the score and status messages:

```python
return f"{self.left_score} - {self.right_score}"
```

### `if __name__ == "__main__":`

This keeps the game runnable as a script while still importable for tests:

```python
if __name__ == "__main__":
    main()
```

---

## 6. How the game logic works

### Coordinates and collisions

The court uses turtle-style coordinates centred at `(0, 0)`. Collision
detection compares the ball’s bounding box with the paddle’s bounding box:

```python
def collides_with_paddle(ball: Ball, paddle: Paddle) -> bool:
    return (ball.x - BALL_RADIUS <= paddle.right
            and ball.x + BALL_RADIUS >= paddle.left
            and ball.y - BALL_RADIUS <= paddle.top
            and ball.y + BALL_RADIUS >= paddle.bottom)
```

This is an **AABB** (*axis-aligned bounding box*) check: if the horizontal and
vertical ranges overlap, there is a collision. It is more predictable than
checking pixel colours and needs no external physics library.

### Paddle spin

When the ball hits a paddle, horizontal speed is reversed and vertical speed is
calculated from the hit position:

```python
offset = (ball.y - paddle.y) / (PADDLE_HEIGHT / 2)
ball.dy = clamp(offset * BALL_SPEED, -BALL_SPEED, BALL_SPEED)
```

- A hit near the centre (`offset` close to `0`) sends the ball straighter.
- A hit near the edge (`offset` close to `1` or `-1`) sends it diagonally.
- `clamp()` keeps the value under control.

### Game loop

The game does not use a blocking `while True`, because that would freeze the
Tkinter event loop and stop keyboard input from being handled. Instead, each
frame schedules the next one:

```python
def _loop(self) -> None:
    ...
    self.screen.ontimer(self._loop, FRAME_MS)
```

`FRAME_MS = 16` gives roughly 60 frames per second.

### CPU opponent

The CPU is intentionally beatable. It only tracks the ball when the ball enters
its half and is moving towards it; when the ball moves away, it returns to the
centre. It also has a dead zone to avoid jitter and moves more slowly than a
human paddle:

```python
tracking = ball.dx > 0 and ball.x >= AI_TRACK_X
target = ball.y if tracking else 0.0
difference = target - paddle.y
if abs(difference) <= dead_zone:
    return 0
return 1 if difference > 0 else -1
```

With `AI_STEP = 5` versus `PADDLE_STEP = 20`, the CPU is a challenge but can be
beaten with angled shots.

### Persistence

The best rally is stored in `best_score.json` next to the program. The file is
ignored by Git so local data is not committed. If the file is missing or
damaged, the game falls back to `0` without crashing.

---

## 7. Tests

The project has **44 tests** with `pytest`:

- `test_game_logic.py`: paddle bounds, collisions, spin, wall bounces, scoring,
  winning, reset and storage.
- `test_ai.py`: CPU direction, dead zone, tracking, return to centre and slower
  movement than a human paddle.

The tests use pytest features such as:

- `tmp_path` to test files without touching real data.
- `pytest.raises` to assert expected errors.
- `pytest.mark.parametrize` to cover several cases with one test.

Example:

```python
def test_saving_an_invalid_record_raises(tmp_path, value):
    with pytest.raises(ValueError):
        save_best_rally(value, tmp_path / "best.json")
```

Continuous integration is configured in `.github/workflows/tests.yml` and runs
the tests on **Python 3.10, 3.11 and 3.12** on every push and pull request.

---

## 8. What the project demonstrates

- Use of the Python **standard library**, with no runtime dependencies.
- Knowledge of `turtle` and its `tkinter` foundation.
- Object-oriented programming with `dataclasses`.
- Separation of concerns: logic, UI, CPU and persistence.
- Geometry-based collision detection instead of pixel checks.
- Event-driven game loop (`ontimer`) instead of a blocking loop.
- Error handling and data validation.
- JSON persistence with atomic writes.
- Automated tests and CI with GitHub Actions.
- Documentation, MIT licence and Git version control.

---

## 9. Possible improvements

- Difficulty levels for the CPU.
- Sound effects and a start menu.
- Power-ups or a two-ball mode.
- An online leaderboard (this would need a backend and an external API).
- A web version with `pygame-web` or JavaScript for a broader portfolio.

---

## 10. Summary

The project meets the assignment: it recreates Pong with `turtle`, draws the
game objects, detects ball–paddle collisions, and defines key controls for both
players. It also adds a clean module structure, automated tests and CI. No
external APIs are used: everything runs locally with the Python standard
library.
