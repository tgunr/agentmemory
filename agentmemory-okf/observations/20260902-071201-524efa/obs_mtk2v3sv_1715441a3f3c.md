---
type: file_edit
title: Update hermes-workspace-context skill documentation
description: Patching SKILL.md with AGENTS.md resolution logic
resource: agentmemory://observation/obs_mtk2v3sv_1715441a3f3c
tags: ["AGENTS.md resolution", "context-file resolution", "directory chain resolution", "runtime placeholder resolution", "cwd precedence", "file_edit"]
timestamp: 2026-09-02T12:33:51.868903+00:00
source: agentmemory
session_id: 20260902_071201_524efa
importance: 5
confidence: 1
---
# Summary

The workspace context skill documentation was updated to include precise technical details regarding how the system resolves AGENTS.md and context files. This ensures developers understand the directory hierarchy and precedence rules used during prompt construction.

## Facts
- AGENTS.md resolution follows a directory chain from git-root to CWD.
- Priority: `AGENTS.override.md` > `AGENTS.md`.
- Logic implemented in `agent/prompt_builder.py`.
- No upward walk occurs outside of a git repository.
- CWD precedence: `terminal.cwd` > `TERMINAL_CWD` > gateway `os.getcwd()`.
- Placeholders `.`/`auto`/`cwd` resolve at runtime.

## Concepts
- AGENTS.md resolution
- context-file resolution
- directory chain resolution
- runtime placeholder resolution
- cwd precedence

## Files
- `skill/hermes-workspace-context/SKILL.md`
- `agent/prompt_builder.py`
- `references/agents-md-resolution-source.md`

_Importance: 5 · Confidence: 1_
