---
type: CommandRun
title: httpx2 package availability check via uv
description: Python 3.13.9 environment at /opt/homebrew/Caskroom/miniconda/base
resource: agentmemory://observation/obs_mtd7rm01_430810dfcf6c
tags: ["Python package management", "uv pip", "httpx", "httpx2", "pip dry-run", "commandrun"]
timestamp: 2026-08-28T17:16:43.679385+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

Investigated whether httpx2 exists as a PyPI package. While `uv pip show` reports httpx2 not found, a dry-run install of httpx2==2.7.0 resolves successfully, indicating the package is available through some index. The install would pull in httpcore2==2.7.0 and upgrade idna from 3.7 to 3.19.

## Facts
- Current httpx version is 0.28.1
- `uv pip show httpx2` reports "Package(s) not found for: httpx2"
- `uv pip install --dry-run httpx2==2.7.0` resolves successfully (6 packages, 67ms)
- Dry-run would install httpcore2==2.7.0 and httpx2==2.7.0
- Dry-run would uninstall idna==3.7 and install idna==3.19

## Concepts
- Python package management
- uv pip
- httpx
- httpx2
- pip dry-run

## Files
- `/opt/homebrew/Caskroom/miniconda/base/bin/python3.13`

_Importance: 4 · Confidence: 1_
