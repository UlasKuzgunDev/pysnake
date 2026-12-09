![PySnake demo](demo.gif)

English | [Türkçe](README.tr.md)

### Classic snake game in the terminal

> [!NOTE]
> A snake game written in Python that runs entirely in the terminal. It has 6 game modes, a separate high score for each mode, and customizable keys and characters. All drawing is done with ANSI escape codes using [pytermkit](https://github.com/UlasKuzgunDev/pytermkit).

> Version: 1.0

## Requirements

- Python 3.12 or newer
- [pynput](https://pypi.org/project/pynput/) (for reading key presses)
- A terminal that supports ANSI colors, at least 71 columns wide and about 45 rows tall

> [!WARNING]
> Key presses are read with `pynput`, which does not work on every system:
> - **Windows:** Works without issues.
> - **macOS:** Works, but the terminal app may need to be allowed under *System Settings → Privacy & Security → Accessibility*.
> - **Linux (X11):** Should work.
> - **Linux (Wayland):** Does not work. When I tested it on Wayland, the game could not detect any key presses, because Wayland does not allow apps to listen to the keyboard globally.
>
> You can check which one your Linux session uses with `echo $XDG_SESSION_TYPE`.

## Download

```bash
git clone https://github.com/UlasKuzgunDev/PySnake
cd PySnake
pip install -r requirements.txt
```

You can also download the project as a ZIP file through the GitHub interface.

## Usage

```bash
python main.py
```

### Main Menu

- `1) Start` — Starts the game. The snake starts moving after the first key press.
- `2) Change game mode` — Selects the game mode.
- `3) Settings` — Changes keys and characters.
- `0) Exit` — Exits the game.

### Controls

| Key | Action |
|:---:|--------|
| `w` | Up |
| `a` | Left |
| `s` | Down |
| `d` | Right |
| `q` | Quit to main menu |

> [!TIP]
> Movement keys can be changed in the settings menu. `q` is reserved and cannot be assigned.

* * *

## Game Modes

| # | Mode | Description |
|:-:|------|-------------|
| 0 | Speed up | Starts at normal speed and gets faster with every food eaten |
| 1 | Easy | Slowest speed |
| 2 | Normal | Normal speed |
| 3 | Faster | Faster than normal |
| 4 | Hard | Fast |
| 5 | Insane | Fastest speed |

> Each mode keeps its own best score. Scores are saved in `data/data.json`.

> [!NOTE]
> Horizontal and vertical movement use different delays, because terminal characters are taller than they are wide. This makes the snake look like it moves at the same speed in every direction.

* * *

## Settings

All settings are saved in `config/settings.json` and can be changed from the menu:

- Up, down, right and left keys
- Snake head character (default: `0`)
- Snake body character (default: `o`)
- Food character (default: `*`)
- Wall character (default: `#`)

> [!WARNING]
> Keys and characters must be a single character. Two actions cannot use the same key.

* * *

## Project Structure

```
PySnake
├── assets
│   └── UI.py
├── config
│   └── settings.json
├── core
│   └── game.py
├── data
│   └── data.json
├── lib
│   └── pytermkit.py
├── main.py
└── requirements.txt
```

- `main.py` — Menus, game loop, drawing and settings.
- `core/game.py` — The `Game` class: game area, snake movement, food and collision checks.
- `assets/UI.py` — Menu texts.
- `lib/pytermkit.py` — Terminal toolkit for colors and cursor control.
- `config/settings.json` — Keys, characters and game mode settings.
- `data/data.json` — Best scores for each mode.
- `requirements.txt` — Required Python packages.
