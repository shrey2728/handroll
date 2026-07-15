# HandRoll 🤚

> An endless runner controlled entirely by your hand in front of a webcam. No keyboard. No mouse. No controller.

HandRoll is a Windows desktop game built in Python. The player holds one hand in front of their webcam — the hand *is* the controller. Move left and right to steer a rolling ball across a procedurally generated continent, jump chasms, slide under obstacles, and charge up an Ultimate Ability unique to each of the 10 playable ball characters. The world never resets: one continuous run traverses a full ten-biome landmass from a coastal highway to a cyber-district skyline, with gradual terrain, palette, and audio transitions between biomes.

The technical core is a MediaPipe Hands CV pipeline tuned for sub-80ms glass-to-action latency on commodity integrated-graphics laptops, running concurrently with a 60 FPS Pygame CE render loop.

---

## Requirements

- Windows 10/11 (x64)
- Python 3.11
- Webcam — 720p minimum, USB preferred (built-in webcams work in good lighting)

## Setup

```bash
git clone https://github.com/your-org/handroll.git
cd handroll
python -m venv .venv && .venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

On first launch a ~20-second calibration flow samples your neutral hand position and lane boundaries. Recalibrate any time from the main menu.

## Controls

| Gesture | Action |
|---|---|
| Hand left / right | Steer ball across lanes |
| Raise hand | Jump |
| Lower hand | Slide |
| Hold closed fist (300–500 ms) | Activate Ultimate Ability |

Lane position (not velocity) drives lateral movement, so you can rest your arm at centre and make small deliberate excursions — this is intentional to reduce fatigue during long runs.

---

## Project Structure

```
handroll/
├── main.py                  # Entry point — initialises subsystems, runs the main game loop
│
├── input/
│   ├── cv_pipeline.py       # OpenCV capture + MediaPipe Hands inference; outputs normalised landmark data at 30–60 fps
│   └── gesture_state.py     # Converts raw landmarks into discrete game events (steer, jump, slide, fist) via EMA filter + state machine
│
├── gameplay/
│   ├── ball.py              # Ball characters — movement, passive ability, Ultimate Ability logic, hit detection
│   ├── obstacle.py          # Obstacle definitions, spawn rules, and scroll movement
│   ├── world.py             # Procedural lane system, biome gradient generation, continuous world scrolling
│   └── scoring.py           # Score, coin collection, speed scaling, Ultimate charge economy
│
├── ui/
│   ├── hud.py               # In-game overlay — score, coin count, Ultimate meter, shield pips
│   ├── menu.py              # Main menu, character select, results screen, settings
│   └── calibration.py       # Guided calibration UI — neutral position sampling, lane boundary setup, lighting check
│
├── audio/
│   └── sounds.py            # Sound effect and music loader/player; biome-aware audio transitions
│
├── persistence/
│   └── db.py                # SQLite-backed save system — unlocks, statistics, achievements, settings; crash-safe writes
│
└── assets/
    ├── images/              # Sprites, backgrounds, UI elements (placeholder → final pipeline in art docs)
    └── sounds/              # .wav / .ogg sound effects and music tracks
```

---

## Git Workflow

```
main   ← stable, always runnable — merged into only when the build is clean
dev    ← daily integration branch
├── feature/your-feature-name
└── fix/your-fix-name
```

Branch from `dev`, not `main`. Name branches `feature/` or `fix/` followed by a short description. Open a PR into `dev` when your work runs without crashing. `dev` merges into `main` at the end of each sprint.

Commit messages follow the format:

```
type: short description

feat: add EMA filter to landmark smoother
fix: jump threshold firing on fast lateral swipe
refactor: extract biome gradient into its own module
```

Keep commits small and focused — one logical change per commit.

---

## Building a Release

```bash
pyinstaller --onedir main.py
# Distributable output lands in dist/main/
```

Use `--onefile` for release candidates (slower startup, single executable). The build packages all assets and dependencies; end users do not need Python installed.

---

*Draft v0.1 — July 2026 — Internal / Confidential*
