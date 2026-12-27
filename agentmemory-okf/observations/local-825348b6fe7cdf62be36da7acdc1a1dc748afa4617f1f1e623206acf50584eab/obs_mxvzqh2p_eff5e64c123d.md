---
type: CommandRun
title: Python environment mismatch in freefall project
description: Terminal diagnostic of .venv, Python version, PIL import path, and env vars
resource: agentmemory://observation/obs_mxvzqh2p_eff5e64c123d
tags: ["Python virtual environment", "PYTHONPATH", "PIL/Pillow package resolution", "Python version mismatch", "venv site-packages precedence", "commandrun"]
timestamp: 2026-12-20T15:18:20.401612+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 6
confidence: 1
---
# Summary

A diagnostic command revealed that the freefall project's virtual environment (Python 3.13.9) is shadowed by a Hermes-managed environment running Python 3.14. PIL and other packages are being resolved from the Hermes python3.14 site-packages via PYTHONPATH, rather than from the project's own .venv. This cross-environment, cross-version package resolution can cause subtle import and compatibility issues.

## Facts
- Project .venv at /Users/davec/Work/freefall/.venv uses Python 3.13.9 via uv 0.12.16, home points to miniconda base
- PIL is imported from /Users/davec/.hermes/installs/.../venv/lib/python3.14/site-packages/PIL/__init__.py, not from the project .venv
- PYTHONPATH is set to the Hermes environment's python3.14 site-packages directory
- sys.path includes both the Hermes python3.14 venv and the project's python3.13 .venv site-packages
- readlink -f .venv/bin/python resolves to /opt/homebrew/Caskroom/miniconda/base/bin/python3.13

## Concepts
- Python virtual environment
- PYTHONPATH
- PIL/Pillow package resolution
- Python version mismatch
- venv site-packages precedence

## Files
- `/Users/davec/Work/freefall/.venv/pyvenv.cfg`

_Importance: 6 · Confidence: 1_
