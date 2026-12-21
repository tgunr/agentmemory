---
type: CommandRun
title: Verified .venv symlink chain and pyenv Python 3.13.2 integrity
description: post_tool_call hook checking venv links, pyenv install, libpython, and PyYAML presence
resource: agentmemory://observation/obs_muuq7gji_200b8b95e058
tags: ["Python virtual environment symlink chain", "pyenv Python version management", "libpython shared library stub detection", "site-packages package verification", "commandrun"]
timestamp: 2026-10-05T04:04:43.515307+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 4
confidence: 1
---
# Summary

A diagnostic shell command verified the Python virtual environment symlink chain is intact: .venv/bin/python3 → python → pyenv 3.13.2 binary. The pyenv 3.13.2 installation contains a full libpython3.13.dylib (5.4MB, not a stub), confirming it is a complete build. PyYAML site-packages remain present in .venv. All checks passed with exit code 0 despite a security scan flag that was auto-approved.

## Facts
- /Users/davec/.venv/bin/python3 is a symlink to python [EXISTS]
- /Users/davec/.venv/bin/python is a symlink to /Users/davec/.pyenv/versions/3.13.2/bin/python3.13 [EXISTS]
- /Users/davec/.pyenv/versions/3.13.2/bin/python3.13 exists [EXISTS]
- pyenv versions installed: 3.12.3 and 3.13.2
- /Users/davec/.pyenv/versions/3.13.2/lib/libpython3.13.dylib is 5,429,424 bytes (not a stub)
- /Users/davec/.venv/lib/python3.13/site-packages/yaml exists
- Command exit code: 0
- Command was flagged by security scan (HIGH nested executable) and auto-approved by smart approval

## Concepts
- Python virtual environment symlink chain
- pyenv Python version management
- libpython shared library stub detection
- site-packages package verification

## Files
- `/Users/davec/.venv/bin/python3`
- `/Users/davec/.venv/bin/python`
- `/Users/davec/.pyenv/versions/3.13.2/bin/python3.13`
- `/Users/davec/.pyenv/versions/3.13.2/lib/libpython3.13.dylib`
- `/Users/davec/.venv/lib/python3.13/site-packages/yaml`

_Importance: 4 · Confidence: 1_
