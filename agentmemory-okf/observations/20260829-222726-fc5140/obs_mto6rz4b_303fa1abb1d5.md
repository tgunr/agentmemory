---
type: file_edit
title: Patched slash command dispatch bug docs across references
description: skill_manage applied 3 patches documenting 4 command.dispatch handler bugs and fixes
resource: agentmemory://observation/obs_mto6rz4b_303fa1abb1d5
tags: ["slash command dispatch", "quick command argument substitution", "subprocess error handling", "shlex.split quote parsing", "Hermes AI gateway", "file_edit"]
timestamp: 2026-09-05T09:34:28.999241+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 6
confidence: 1
---
# Summary

The skill_manage tool patched reference documentation to detail four confirmed bugs in the Hermes slash command dispatch handler and their fixes. The patches cover scope issues with a substitution helper, subprocess timeout handling, shlex quote parsing, and a missing call to the argument substitution helper in `_dispatch_quick` which was the root cause of `/classify` and `/optimize` receiving empty prompts.

## Facts
- Bug A: NameError because `_substitute_quick_command_args` referenced as bare name in `server.py` globals; fix: import helper explicitly at top of file.
- Bug B: `subprocess.run(..., timeout=30)` with no try/except lets `TimeoutExpired` escape on cold Ollama model load; fix: raise timeout to 120s, catch `TimeoutExpired` → error 4019, catch other `Exception` → error 4020.
- Bug C: `shlex.split(arg)` raises `ValueError: No closing quotation` on unbalanced quotes; fix: wrap in try/except, fall back to `[arg]`.
- Bug D: `_dispatch_quick` never called `_substitute_quick_command_args`, so `$1`/`$@` expanded to nothing causing "No prompt argument"; fix: call helper when `arg` is non-empty before `subprocess.run`.
- Three operations applied: patch to `references/internal-error.md`, patch to `references/dispatch-paths.md`, and one patch with null file_path.

## Concepts
- slash command dispatch
- quick command argument substitution
- subprocess error handling
- shlex.split quote parsing
- Hermes AI gateway

## Files
- `references/internal-error.md`
- `references/dispatch-paths.md`

_Importance: 6 · Confidence: 1_
