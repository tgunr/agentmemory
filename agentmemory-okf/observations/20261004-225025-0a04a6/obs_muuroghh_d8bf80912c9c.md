---
type: CommandRun
title: Compared venv python wrapper vs pyenv python binary
description: Diagnostic shell command inspecting /Users/davec/.venv/bin/python and pyenv 3.13.2 interpreter
resource: agentmemory://observation/obs_muuroghh_d8bf80912c9c
tags: ["Python virtual environment wrapper script", "pyenv", "hardlink vs copy vs symlink", "inode", "Mach-O binary", "commandrun"]
timestamp: 2026-10-05T04:45:56.198650+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

Ran stat, file, cat, and ls to compare the virtualenv python entry point with the underlying pyenv Python 3.13.2 binary. Results show they are distinct files with different inodes and sizes; the venv python is only 50 bytes, confirming it is a lightweight wrapper rather than the actual Mach-O interpreter, while pyenv provides the real 33KB binary.

## Facts
- /Users/davec/.venv/bin/python is 50 bytes, inode 29095846, links=1
- /Users/davec/.pyenv/versions/3.13.2/bin/python3.13 is 33816 bytes, inode 53659884, links=1
- Different inodes and sizes prove the venv python is neither a hardlink nor an identical copy of the pyenv binary
- The 50-byte venv python is too small to be a real interpreter and functions as a wrapper script

## Concepts
- Python virtual environment wrapper script
- pyenv
- hardlink vs copy vs symlink
- inode
- Mach-O binary

## Files
- `/Users/davec/.venv/bin/python`
- `/Users/davec/.pyenv/versions/3.13.2/bin/python3.13`

_Importance: 5 · Confidence: 1_
