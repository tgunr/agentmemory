---
type: CommandRun
title: Failed basic-pitch installation in venv
description: Attempting to set up a virtual environment for basic-pitch
resource: agentmemory://observation/obs_mtnbspvc_a5204e6b3dee
tags: ["python virtualenv", "pyenv", "basic-pitch", "environment setup", "commandrun"]
timestamp: 2026-09-04T19:07:15.572704+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 4
confidence: 1
---
# Summary

The attempt to create a virtual environment and install the 'basic-pitch' library failed because the shell could not locate the 'python3.12' executable. This is likely due to pyenv not being configured in the current shell session or the version not being globally set.

## Facts
- Command 'python3.12' not found in PATH despite being available via pyenv
- pyenv reports version 3.12.3 is available
- Virtual environment creation failed, leading to 'No such file or directory' for the python binary

## Concepts
- python virtualenv
- pyenv
- basic-pitch
- environment setup

_Importance: 4 · Confidence: 1_
