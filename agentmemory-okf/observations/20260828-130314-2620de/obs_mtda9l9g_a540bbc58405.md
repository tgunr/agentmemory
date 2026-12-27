---
type: file_edit
title: Rewrote "Critical gotcha" section in projects-use-workflow SKILL.md
description: Documented two distinct relocation paths (terminal auto-cd vs /pu quick command) and mandatory follow-up cd
resource: agentmemory://observation/obs_mtda9l9g_a540bbc58405
tags: ["working directory relocation", "HERMES_CWD marker", "quick command subprocess", "project switching workflow", "file_edit"]
timestamp: 2026-08-28T18:26:41.761493+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 5
confidence: 1
---
# Summary

The SKILL.md gotcha section was rewritten to accurately describe two relocation mechanisms: terminal-tool `use` auto-relocates via the HERMES_CWD marker, while `/pu` quick command does not relocate the shell and may lack session id. A mandatory follow-up cd one-liner using the `switch` subcommand was added so the live working dir matches after history-only use.

## Facts
- Edited /Users/davec/.hermes/profiles/cc/skills/productivity/projects-use-workflow/SKILL.md
- Replaced old "subprocess cannot cd the agent shell" note with "how the working dir actually moves" section
- Path A: running `use` via terminal tool auto-updates self.cwd via __HERMES_CWD_{sid}__ marker parsed by tools/environments/base.py
- Path B: `/pu` runs in ephemeral subprocess; cd does not persist; env may lack HERMES_SESSION_ID
- Added mandatory follow-up one-liner: cd "$(python3 .../projects.py switch <name>)" where switch prints resolved path without state.db write or marker
- Clarified /pu = history linkage (+ state.db cwd for sidebar) only; live shell relocation requires terminal `use` or the cd one-liner

## Concepts
- working directory relocation
- HERMES_CWD marker
- quick command subprocess
- project switching workflow

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects-use-workflow/SKILL.md`

_Importance: 5 · Confidence: 1_
