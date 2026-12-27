---
type: CommandRun
title: Checked pyc mtimes and git tracking status in __pycache__ dirs
description: Investigated compiled Python cache files in two skill directories
resource: agentmemory://observation/obs_muuq1d0b_8cb078ba12bf
tags: ["__pycache__", "Python bytecode", "mtime", "gitignore", "untracked build artifacts", "commandrun"]
timestamp: 2026-10-05T03:59:58.999889+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 4
confidence: 1
---
# Summary

Ran a terminal command to inspect per-file modification times of .pyc files in __pycache__ directories for model-selection-routing and classify scripts, then verified git worktree status and tracking. The output confirms __pycache__ directories are git-ignored and contain only untracked build artifacts, with Python 3.11 and 3.14 bytecode variants present. The command was initially flagged by a security scan for nested executable body analysis but was auto-approved.

## Facts
- router.cpython-311.pyc: 2026-10-03 09:56:23, 27728 bytes
- router.cpython-314.pyc: 2026-10-03 10:06:31, 27978 bytes
- _hermes_home.cpython-311.pyc: 2026-10-03 09:56:22, 1479 bytes
- _hermes_home.cpython-314.pyc: 2026-09-29 13:06:02, 1510 bytes
- Source tree is a git worktree: true
- __pycache__ matched .gitignore line 1 pattern
- No __pycache__ files are tracked by git (untracked build junk)
- Command time: 2026-10-04 22:59:58

## Concepts
- __pycache__
- Python bytecode
- mtime
- gitignore
- untracked build artifacts

## Files
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/scripts/__pycache__/router.cpython-311.pyc`
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/scripts/__pycache__/router.cpython-314.pyc`
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/scripts/__pycache__/_hermes_home.cpython-311.pyc`
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/scripts/__pycache__/_hermes_home.cpython-314.pyc`

_Importance: 4 · Confidence: 1_
