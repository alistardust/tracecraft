# Tracecraft

Python-native tool for visually designing and programmatically generating audio electronics layouts.

Covers guitar wiring diagrams, stripboard/perfboard/PCB layouts, and point-to-point builds for
guitar pedals, amps, headphone amps, and other audio electronics.

Both **interactive** (GUI editor) and **scriptable** (Python API).

## Status

🚧 Early design phase — not yet functional.

## Planned Subsystems

- **Core domain model** — components, connections, positions, nets
- **Renderer** — SVG output of layouts
- **GUI** — interactive drag-and-drop editor
- **Python scripting API** — programmatic layout generation
- **Wiring analysis engine** — switch position → active pickup combinations
- **File format** — save/load projects

## Development

```bash
uv pip install -e ".[dev]"
pytest
mypy .
ruff check .
black .
```
