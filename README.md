# DevEx Environment Bootstrapping Agent

Setting up a new work computer for a programmer usually takes days of installing messy software.
This AI acts like a wizard that installs everything automatically in minutes,
so the new hire can start working on day one.

<!-- current-status:start -->
## Current status

Last update applied: 2026-12-27.

**Changed in this update**

- The run command in this README now starts the program as a module, on a folder that exists.
- Updated `.gitignore`.

**Checked**

- Python 3.12 on macOS: dependencies install, and the command writes `bootstrap.sh` and `ONBOARDING.md`.

**Not checked**

- This repository has no automated tests.
- The generated `bootstrap.sh` was not run.
<!-- current-status:end -->

## What This Is

A CLI that:

- Scans a project folder for language/dependency hints.
- Generates:
  - `bootstrap.sh` -- a generic setup script.
  - `ONBOARDING.md` -- a simple checklist.

## IP-Safety Boundaries

- No internal company scripts or secrets.
- Only uses generic commands (for example, `python -m venv`, `npm install`).
- Suitable for open-source use.

## Files

- `src/main.py` -- CLI entry.
- `src/scanner.py` -- detect basic stack.
- `src/generator.py` -- write files.

## Example

```bash
python -m src.main --project-path . --output-dir out
```
