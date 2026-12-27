---
type: CommandRun
title: Install librosa Python package via pip
description: Python 3.13.2 with pyenv, exit code 0
resource: agentmemory://observation/obs_mtnb35jk_978d283eb3ab
tags: ["pip package installation", "Python dependency management", "librosa", "pyenv", "commandrun"]
timestamp: 2026-09-04T18:47:22.827773+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 5
confidence: 1
---
# Summary

Installed the librosa audio processing library using pip with Python 3.13.2. The command succeeded with exit code 0, though warnings appeared about an invalid "~equests" distribution in site-packages, indicating a pre-existing corrupted package metadata issue unrelated to librosa.

## Facts
- Command: python3 -m pip install --quiet librosa 2>&1 | grep -v "notice" | tail -3
- Exit code 0 indicates successful installation
- Warnings about invalid distribution ~equests in /Users/davec/.pyenv/versions/3.13.2/lib/python3.13/site-packages
- Python environment managed by pyenv at version 3.13.2

## Concepts
- pip package installation
- Python dependency management
- librosa
- pyenv

## Files
- `/Users/davec/.pyenv/versions/3.13.2/lib/python3.13/site-packages`

_Importance: 5 · Confidence: 1_
