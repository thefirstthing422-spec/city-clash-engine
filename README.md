# City Clash Engine 🏙️

A tiny, dependency-free **city-builder + raid simulation engine** in pure
Python. Build a city, train troops, raid a rival village — all from code,
zero external assets, zero installs.

Built by [Neyoo](https://www.instagram.com/1neyooo_editor), a video editor
from Dudhnoi, Assam, India 🇮🇳 — proof that a game engine core can start
from one file and honest tests.

> Original project. Not affiliated with Supercell or any other game studio.
> No third-party art, music, or code — every number and rule is our own.

## Quick start (30 seconds)

```bash
git clone <repo-url>
cd city-clash-engine
python3 main.py --demo     # starter city map + attack simulation
python3 main.py            # interactive: train barb 10 / attack / map
python3 tests/test_engine.py
```

Requires Python 3.10+. No pip installs. Works on Windows, macOS, Linux,
and Android (Termux).

## What's inside

| System | Detail |
|---|---|
| Economy | Gold / elixir / gems, storage caps, mines, pumps, houses, shops |
| Buildings | 13 types, placement collision, upgrade scaling, wall ring + gate |
| Troops | Barbarian, archer, giant, goblin — train cost, housing, stats |
| Combat | Troops seek targets, cannons/archer towers shoot back, loot, trophies, destruction %, 3-star result |
| Pathfinding | A* on a tile grid (real scale logic: 1 tile = 4 m, human = 1.8 m) |
| Starter city | Procedurally filled, 91 buildings — no empty shell |
| Save/load | Plain JSON, portable to web/Android shells |

The core (`city_clash/engine.py`, ~230 lines) is platform-free on purpose:
the same rules can power a terminal game, a web 3D shell, a Kivy/Buildozer
Android APK, or a Godot port. See `docs/ROADMAP.md`.

## Why contribute?

- **Beginner-friendly:** one readable file, tests for every system, and
  labelled [good first issues](docs/GOOD_FIRST_ISSUES.md) — translations
  (Hindi, Assamese, Bengali…), new buildings/troops, balance tweaks.
- **Real users, real feedback:** the engine already powers a playable
  web version; your PR ships to players, not a drawer.
- **Fast reviews:** small PRs reviewed within 48 hours. Be kind, see
  [CONTRIBUTING.md](CONTRIBUTING.md).

## Project status

Alpha (v0.1.0). Logic + terminal play verified by tests (6/6).
Graphics shells live outside this repo. See [CHANGELOG.md](CHANGELOG.md).

## Licence

MIT — see [LICENSE](LICENSE). Use it, fork it, build your own city.
