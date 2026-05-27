# Tracecraft — Copilot Instructions

## Project Purpose

Python-native tool for visually designing and programmatically generating audio electronics
layouts. Covers guitar wiring diagrams, stripboard/perfboard/PCB layouts, and point-to-point
builds for guitar pedals, amps, headphone amps, and other audio electronics.

Both **interactive** (GUI editor) and **scriptable** (Python API). Deliberately broader than
guitar-only — any audio electronics build is in scope.

This is a companion project to [Ali_Stardust_Electronics](https://github.com/alistardust/Ali_Stardust_Electronics),
which uses Tracecraft for diagram output.

---

## Status: Early Design Phase

**No subsystem has been designed or implemented yet.**

### Planned subsystems (not yet specced — do not implement without a design doc)

| Subsystem | Purpose |
|---|---|
| Core domain model | Components, connections, positions, nets |
| Renderer | SVG output of layouts via `drawsvg` |
| GUI | Interactive drag-and-drop editor |
| Python scripting API | Programmatic layout generation |
| Wiring analysis engine | Switch position → active pickup combinations |
| File format | Save/load projects |

### Where to start

The next session should begin by designing **one subsystem at a time** using the brainstorming
skill. Recommended order: core domain model first (everything else builds on it), then renderer,
then API, then GUI.

**Before writing any code:** invoke the `brainstorming` skill and work through a full design →
spec → plan cycle for whichever subsystem is next.

---

## Primary Stack

| Layer | Tool |
|---|---|
| Language | Python 3.12+ |
| SVG rendering | `drawsvg` (preferred) or `svgwrite` |
| GUI framework | TBD — not yet decided |
| Dependency management | `uv` (lockfile committed) |
| Testing | pytest |
| Linting / formatting | Ruff + Black |
| Type checking | mypy --strict |

---

## Build & Dev Commands

```bash
uv pip install -e ".[dev]"          # install with dev extras
pytest                               # full test suite
pytest tests/path/to/test_file.py   # single test file
pytest -k "test_name"               # single test by name
mypy .                               # type check
ruff check .                         # lint
black .                              # format
```

---

## Key Conventions (established, apply from day one)

- Units always explicit in variable names: `resistance_ohms`, `frequency_hz` — never bare `r`, `f`
- No hardcoded component values — named constants at top of each module
- Every rendering function produces output when run standalone (`if __name__ == "__main__"`)
- Designs are parameterised — functions take component values, not hardcoded circuit topologies
- Component types (pickup, switch, pot, jack) are Python dataclasses with typed fields
- Wires are connections between named terminal points on components — never positional/implicit

---

## Name Origin

**Tracecraft** — *trace* (copper PCB trace) + *craft* (making/artisanship).
Chosen over Gaincraft, Toneforge, and others. PyPI name `tracecraft` is unclaimed.
