# Project Guidance

Project-owned knowledge the generated `AGENTS.md` entrypoint must not own.
Structured tracking stays in `nb`.

## Purpose

**icecream-truck** (`ictruck`) enhances the `icecream` debugging library with
flavored traces, hierarchical module/flavor configuration, custom printer
factories, and ready-made output recipes (stdlib `logging`, `rich`, `sundae`).

This project is in **maintenance mode** (`Development Status :: 7 - Inactive`)
and is superseded by `python-ictr` (`ictr` on PyPI).

## Tech Stack

- **Language:** Python 3.12+ (`typing-extensions`)
- **Core Dependencies:** `icecream`, `colorama`, `absence`, `accretive`,
  `dynadoc`, `frigid`; optional `rich` extra
- **Build & Packaging:** Hatch (`hatchling`)
- **QA & Docs:** Ruff, isort, Pyright, Vulture, Pytest + Coverage, Hypothesis,
  Sphinx, Towncrier

## Notes

- Public API modules live under `sources/ictruck/` (`configuration`,
  `exceptions`, `printers`, `vehicles`, and `recipes/{logging,rich,sundae}`).
- Established multi-argument public/helper functions keep positional parameter
  compatibility (`# noqa: PLR0913, PLR0917`) while in maintenance mode.
- Historical pre-spinoff `ictr` design notes from `.auxiliary/notes/` were
  archived to the `python-ictr` notebook under `artifacts/`.
