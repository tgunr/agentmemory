---
type: CommandRun
title: Terminal copy fails with resource deadlock; venv stat sizes shown
description: Workdir /Users/davec/Desktop/DXF/imgtagplus
resource: agentmemory://observation/obs_mwz9qs5g_e6178249ad4b
tags: ["terminal command", "file copy error", "resource deadlock", "virtual environment", "commandrun"]
timestamp: 2026-11-27T17:42:07.108162+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to copy .venv/.gitignore to /tmp/test_gitignore.txt but the copy failed with a macOS "Resource deadlock avoided" error during fcopyfile. The subsequent stat command succeeded, showing very small file sizes for the virtual environment files (.venv/bin/python is only 7 bytes, likely a symlink). The overall exit code was 0.

## Facts
- Command: cp .venv/.gitignore /tmp/test_gitignore.txt; cat; stat -f "%z %N" .venv/.gitignore .venv/pyvenv.cfg .venv/bin/python
- Copy failed: "cp: /tmp/test_gitignore.txt: fcopyfile failed: Resource deadlock avoided"
- Stat sizes: .venv/.gitignore=69 bytes, .venv/pyvenv.cfg=362 bytes, .venv/bin/python=7 bytes
- Exit code was 0 despite copy failure; error_message null
- task_id 20261005_021022_78c10e, duration_ms 267

## Concepts
- terminal command
- file copy error
- resource deadlock
- virtual environment

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/.venv/.gitignore`
- `/tmp/test_gitignore.txt`
- `/Users/davec/Desktop/DXF/imgtagplus/.venv/pyvenv.cfg`
- `/Users/davec/Desktop/DXF/imgtagplus/.venv/bin/python`

_Importance: 3 · Confidence: 1_
