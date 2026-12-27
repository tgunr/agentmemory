---
type: CommandRun
title: Diagnosed ~/.venv Python version and checked bootstrap.py revert status
description: Read-only environment check in /Users/davec/hermes-webui
resource: agentmemory://observation/obs_muuv0m4n_b61bebb9b4f2
tags: ["Python venv", "pyenv version symlinks", "git status and diff", "bootstrap.py revert check", "Tirith security scan approval", "commandrun"]
timestamp: 2026-10-05T06:19:22.244071+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 3
confidence: 1
---
# Summary

The agent ran a read-only diagnostic to confirm the venv interpreter version and whether bootstrap.py had been reverted. The venv is pinned to pyenv Python 3.13.2, untouched recently, with yaml intact, but bootstrap.py still contains one added line. The security scanner flagged the nested command and smart approval auto-approved it.

## Facts
- /Users/davec/.venv/bin/python and /Users/davec/.venv/bin/python3 are symlinks resolving to /Users/davec/.pyenv/versions/3.13.2/bin/python3.13
- pyvenv.cfg home is /Users/davec/.pyenv/versions/3.13.2/bin and version_info is 3.13.2, so the venv remains on Python 3.13.2
- pyvenv.cfg mtime is Jul 11 16:17:50 2025 and site-packages mtime is Sep 28 14:05:33 2026
- No files under ~/.venv were modified in the last 3 hours (find returned blank)
- yaml is still present at /Users/davec/.venv/lib/python3.13/site-packages/yaml
- git shows bootstrap.py still has 1 insertion and status M bootstrap.py, so it was NOT reverted/clean
- The command was flagged by Tirith security scan (nested executable body unresolved) and auto-approved by smart approval

## Concepts
- Python venv
- pyenv version symlinks
- git status and diff
- bootstrap.py revert check
- Tirith security scan approval

## Files
- `/Users/davec/.venv/bin/python`
- `/Users/davec/.venv/pyvenv.cfg`
- `/Users/davec/.venv/lib/python3.13/site-packages`
- `/Users/davec/hermes-webui/bootstrap.py`

_Importance: 3 · Confidence: 1_
