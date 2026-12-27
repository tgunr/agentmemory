---
type: CommandRun
title: Git diff shows merge conflict in config_defaults.py
description: Unresolved conflict between HEAD and branch 15578ef213 in auxiliary config defaults
resource: agentmemory://observation/obs_mxm3z2zm_9d01b187a411
tags: ["merge conflict", "config defaults", "auxiliary LLM", "context_length registration", "commandrun"]
timestamp: 2026-12-13T17:19:18.754785+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 6
confidence: 1
---
# Summary

A git diff on hermes_cli/config_defaults.py reveals an unresolved three-way merge conflict. HEAD keeps a minimal compression entry, while the incoming commit registers auxiliary.compression.context_length and re-adds a skills_hub aux block with extended documentation. The conflict must be resolved by combining both: keep context_length registration, skills_hub entry, and the explanatory comments.

## Facts
- File: hermes_cli/config_defaults.py around line 744
- HEAD side defines compression as _aux(120, no_progress_timeout=None) with comment noting web_extract/session_search/skills_hub no longer use aux LLM
- Incoming side (15578ef213) defines compression as _aux(120, no_progress_timeout=None, context_length=None) and adds skills_hub as _aux(30)
- Incoming side adds context_length registration so `hermes config set` does not warn "Hermes may not read it"
- Conflict markers <<<<<<< HEAD / ======= / >>>>>>> present; merge unresolved

## Concepts
- merge conflict
- config defaults
- auxiliary LLM
- context_length registration

## Files
- `hermes_cli/config_defaults.py`

_Importance: 6 · Confidence: 1_
