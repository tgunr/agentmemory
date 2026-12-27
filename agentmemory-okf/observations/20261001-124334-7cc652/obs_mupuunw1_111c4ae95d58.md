---
type: CommandRun
title: Python3 locations and dxf-colorize palette output
description: Terminal check of python3 availability and dxf-colorize color names
resource: agentmemory://observation/obs_mupuunw1_111c4ae95d58
tags: ["python3 installation", "dxf-colorize palette", "color names", "commandrun"]
timestamp: 2026-10-01T18:15:53.709476+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 2
confidence: 1
---
# Summary

The terminal command verified several python3 interpreters across hermes toolchains, homebrew, conda, and system paths, then queried dxf-colorize's built-in color palette, confirming named colors like crimson and orange are available with a successful exit code.

## Facts
- Multiple python3 installations found: ~/.hermes/tools/python-3.14.7+, ~/.hermes/installs/.../venv/bin/python3, /opt/homebrew/Caskroom/miniconda/base/bin/python3, /opt/homebrew/bin/python3, /usr/bin/python3
- `dxf-colorize --color-names` lists built-in palette colors including #FF1E56 ~crimson and #FF9A00 ~orange
- Command exited with code 0 and no error

## Concepts
- python3 installation
- dxf-colorize palette
- color names

_Importance: 2 · Confidence: 1_
