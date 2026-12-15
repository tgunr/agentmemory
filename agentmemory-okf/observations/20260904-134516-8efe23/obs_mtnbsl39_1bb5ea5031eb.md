---
type: CommandRun
title: Check installed Python versions
description: Investigating available Python environments via pyenv and system paths
resource: agentmemory://observation/obs_mtnbsl39_1bb5ea5031eb
tags: ["pyenv", "python version management", "shims", "commandrun"]
timestamp: 2026-09-04T19:07:09.377098+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 2
confidence: 1
---
# Summary

The user executed a diagnostic command to map available Python versions across pyenv and system paths. This identifies that while 3.13.2 is the active pyenv version, 3.12.3 is also readily available.

## Facts
- pyenv has 3.12.3 and 3.13.2 installed
- Current pyenv version is 3.13.2
- Python 3.12 shim is available at /Users/davec/.pyenv/shims/python3.12

## Concepts
- pyenv
- python version management
- shims

## Files
- `~/.pyenv/versions/3.12.3`
- `~/.pyenv/versions/3.13.2`

_Importance: 2 · Confidence: 1_
