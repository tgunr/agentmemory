---
type: CommandRun
title: Precondition audit and .pyc cleanup
description: Ran /tmp/qc-pre.py, removed 3 dated .pyc files, checked git status
resource: agentmemory://observation/obs_muuq5bsn_aeffa3fb86ba
tags: ["precondition audit", "pyc cleanup", "interpreter pinning", "venv durability", "git status", "commandrun"]
timestamp: 2026-10-05T04:03:04.048639+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 5
confidence: 1
---
# Summary

Executed a read-only precondition audit via /tmp/qc-pre.py verifying interpreter leads for hermes commands, then removed three .pyc files dated 2026-10-03 from model-selection-routing and classify __pycache__ dirs while preserving pre-existing bytecode. Finally checked git status of /Volumes/alpha/sources/hermes-knowledge, expecting only SKILL.md backup artifacts.

## Facts
- Command: /usr/bin/python3 /tmp/qc-pre.py followed by cleanup loop and git status --porcelain
- Precondition result: READY=yes; commands action, am, classify, session-merge, session-move, session-transfer, token-audit all ok with lead=python3
- Interpreter split: /usr/bin/python3 = 8 commands, hermes-agent venv 3.11 = 3 commands, bare python3 = 7 commands, other interpreters = 22
- Venv durability: venv exists at /Users/davec/.local/share/uv/python/cpython-3.11.11-macos-aarch64-none/bin/python3.11 inside /Users/davec/.hermes/hermes-agent git worktree
- DOC SCAN found bare python3 in 7 documented locations across macos, research, config, and archive SKILL.md files
- Cleanup targeted router.cpython-311.pyc, router.cpython-314.pyc, and _hermes_home.cpython-311.pyc only if mtime dated 2026-10-03
- _hermes_home.cpython-314.pyc from 2026-09-29 kept as pre-existing
- Git status expected to show only pre-existing SKILL.md.bak-prepin backups (untracked-by-design)

## Concepts
- precondition audit
- pyc cleanup
- interpreter pinning
- venv durability
- git status

## Files
- `/tmp/qc-pre.py`
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/scripts/__pycache__/router.cpython-311.pyc`
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/scripts/__pycache__/router.cpython-314.pyc`
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/scripts/__pycache__/_hermes_home.cpython-311.pyc`
- `/Volumes/alpha/sources/hermes-knowledge`

_Importance: 5 · Confidence: 1_
