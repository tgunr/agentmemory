---
type: file_write
title: Created shell diagnostic script /tmp/qc-shells.py
description: Read-only script comparing python3 resolution between login zsh and login bash
resource: agentmemory://observation/obs_muur0q0a_f57774ddaaa2
tags: ["login shell initialization files", "pyenv", "python3 PATH resolution", "subprocess shell execution", "file_write"]
timestamp: 2026-10-05T04:27:28.806508+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 4
confidence: 1
---
# Summary

A diagnostic script was created to explain why login zsh and login bash resolve different python3 executables. It inspects shell initialization files and pyenv environment settings to identify initialization-order or PATH differences. This is useful for debugging inconsistent interpreter selection across shells.

## Facts
- Wrote a 1465-byte Python script at /tmp/qc-shells.py, resolved to /private/tmp/qc-shells.py; write verified and lint status ok.
- Script runs [shell, "-lc", cmd] via subprocess for zsh and bash with capture_output, text, timeout=30, and prints which python3 is found plus version.
- Script checks shell rc files .zshrc, .zprofile, .zshenv, .bashrc, .bash_profile, .profile for needles pyenv, PYENV, and hermes/tools/python.
- Script prints PYENV_ROOT and pyenv version for login zsh and login bash, including a pyenv-not-on-PATH fallback.

## Concepts
- login shell initialization files
- pyenv
- python3 PATH resolution
- subprocess shell execution

## Files
- `/tmp/qc-shells.py`
- `/private/tmp/qc-shells.py`

_Importance: 4 · Confidence: 1_
