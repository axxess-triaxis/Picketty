# AGENTS.md

Guidance for AI coding agents (Claude Code, Codex, Copilot, Cursor and others) working in this repository.

## Purpose

AI Infra Summit 2026 entry: a simulated bimanual VLA (vision-language-action) table-setting task, with a bonus track driving the same task from Speechmatics speech input.

## Repository map

- `src/aisummit/`: the package; `python -m aisummit.demo` is the entry point
- `tests/`: `test_grasping.py`, `test_pick_and_place.py`
- `assets/`: simulation assets
- `.env.example`: Speechmatics and model keys (names only)

## Commands

```bash
uv sync
uv run pytest tests/ -v
uv run python -m aisummit.demo --input text --instruction "pick up the cup and move it to the left side of the table"
```

## CI

`ci.yml` runs pytest on every pull request and on `master`; CodeQL also runs.

## Rules

- Simulation only: there is no hardware path.
- Keep API keys in `.env`; never commit them.
- Never commit secrets, tokens or `.env` files; document new variables by name only.
- Keep changes small and focused; match the style of the surrounding code.

## Further reading

- `README.md`: tracks, setup and demo commands
