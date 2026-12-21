---
type: FileRead
title: projects use workflow and multi-profile propagation
description: Read SKILL.md documenting /projects use implementation and profile sync
resource: agentmemory://observation/obs_mtda7ow2_fe48bb6e9c80
tags: ["projects CLI", "multi-profile propagation", "SQLite session cwd", "idempotent patching", "verification script", "HERMES_PROJECT_FILE", "fileread"]
timestamp: 2026-08-28T18:25:13.151204+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 6
confidence: 1
---
# Summary

The read captured workflow docs for adding a persistent projects `use` command that updates session cwd through SQLite and emits a CD marker for the agent shell. Because projects.py is duplicated across 10 profiles, changes require idempotent propagation and full verification. The documented gotchas prevent temp registry leakage, broken symlinks, and blocked config.yaml edits.

## Facts
- SKILL.md lines 60-120 documents a `/projects use` agent command: commands run in their own ephemeral shell, so a `cd` inside does not persist; `/pu` only links history, while the agent path reads the `CD:` marker and actually changes directory.
- Planned additive implementation in projects.py includes `_state_db_path()` returning `$HERMES_HOME/state.db` when present, `_set_session_cwd(session_id, path)` updating sqlite3 `cwd` with guards, and `cmd_use(args, data)` linking, setting cwd, and printing `CD: path` unless `--no-cd` is used or no project path exists.
- The parser adds a `use` subcommand with required `name`, `--session`, `--note`, and `--no-cd`; a docstring usage line is also updated. The patch is additive and safe to re-apply, with helpers before `build_parser`, the parser line after the switch subparser line, and the docstring line after the switch name usage.
- projects.py is duplicated across 10 profiles: 9 per-profile copies for ai, cc, default, develop, ollama, personal, ranch, shop, and systems, plus 1 global fallback at `~/.hermes/skills/productivity/projects/scripts/projects.py`. Editing one copy does not update the others; use an idempotent propagator that skips when `def cmd_use` is already present, then run `python3 scripts/verify_projects.py` expecting 126/126.
- Gotchas include unsetting `HERMES_PROJECT_FILE` before real registry use or scoping it per command to avoid temp-registry leakage; a dangling symlink at the personal profile projects path can break mkdir/cp and should be replaced with a real directory copy; and config.yaml is security-protected with agent writes blocked, so use `hermes config set quick_commands.pu.command '...'` instead.

## Concepts
- projects CLI
- multi-profile propagation
- SQLite session cwd
- idempotent patching
- verification script
- HERMES_PROJECT_FILE

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects/SKILL.md`

_Importance: 6 · Confidence: 1_
