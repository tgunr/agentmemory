---
type: file_edit
title: Updated CD marker documentation in SKILL.md
description: Patch replaced CD marker description with dual-format marker and backend auto-relocation details
resource: agentmemory://observation/obs_mtda9e29_213ccbbe3263
tags: ["CD marker", "terminal backend auto-relocation", "session ID", "SKILL.md documentation", "file_edit"]
timestamp: 2026-08-28T18:26:32.431044+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 4
confidence: 1
---
# Summary

A patch updated the CD marker section in SKILL.md documentation to describe a dual-format output: a human-readable `CD: <path>` hint plus a runtime-parseable `__HERMES_CWD_{session_id}__<path>__HERMES_CWD_{session_id}__` marker. The new marker enables the local terminal backend (`_extract_cwd_from_output`) to auto-relocate `self.cwd` when `use` runs through the terminal tool, eliminating the need for a separate `cd` command. The `--no-cd` flag suppresses both markers, leaving only the history link.

## Facts
- File modified: /Users/davec/.hermes/profiles/cc/skills/productivity/projects-use-workflow/SKILL.md
- CD marker now prints both `CD: <path>` human-readable hint and `__HERMES_CWD_{session_id}__<path>__HERMES_CWD_{session_id}__` runtime-parseable marker
- Runtime marker is read by LOCAL terminal backend in `tools/environments/base.py._extract_cwd_from_output`
- When `use` runs through terminal tool, backend auto-relocates `self.cwd` — no separate `cd` needed
- With `--no-cd`, both markers are suppressed (history link only)
- Lint status: skipped (no linter for .md files)

## Concepts
- CD marker
- terminal backend auto-relocation
- session ID
- SKILL.md documentation

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects-use-workflow/SKILL.md`

_Importance: 4 · Confidence: 1_
