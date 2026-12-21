---
type: CommandRun
title: PIL ImportError blocks screenshot menubar crop
description: Terminal command failed due to broken Pillow installation on Python 3.14
resource: agentmemory://observation/obs_mxvzt7hg_e3acc988b316
tags: ["Pillow/PIL _imaging import error", "Python 3.14 compatibility", "screencapture macOS", "commandrun"]
timestamp: 2026-12-20T15:20:27.940003+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to capture a screenshot and crop the menubar region using Pillow, but failed because the Pillow installation in a Python 3.14 virtual environment cannot import the _imaging C extension. The crop/resize/save step never executed, so the expected output file /tmp/ff3-menubar.png does not exist.

## Facts
- Command: screencapture -x -o /tmp/ff3.png followed by PIL image crop/resize via heredoc, then ls -la /tmp/ff3-menubar.png
- Error: ImportError: cannot import name '_imaging' from 'PIL' in PIL/Image.py line 94
- Python environment: /Users/davec/.hermes/installs/977a2b64e85cdb79/environments/f6e7cbbd93f748d9a0ad06baf90b9951/venv/lib/python3.14/site-packages/PIL
- Exit code: 1, status: error, duration: 604ms
- Output file /tmp/ff3-menubar.png was not created; ls reported "No such file or directory"
- Command was auto-approved via saved 'always' approval for heredoc script execution

## Concepts
- Pillow/PIL _imaging import error
- Python 3.14 compatibility
- screencapture macOS

## Files
- `/tmp/ff3.png`
- `/tmp/ff3-menubar.png`

_Importance: 4 · Confidence: 1_
