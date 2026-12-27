---
type: CommandRun
title: Grep install.sh for brain/pip/uv references
description: scripts/install.sh Python brain installation details
resource: agentmemory://observation/obs_mxw19t11_70b9ff6620fe
tags: ["shell script", "Python virtual environment", "uv package manager", "pip install", "Freefall app", "brain.json", "installation script", "commandrun"]
timestamp: 2026-12-20T16:01:21.973203+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

A terminal grep searched scripts/install.sh for brain, pip, and uv references in the freefall project. The script installs a Python virtual environment ("brain") using uv or pip, requires Python 3.11+, records configuration in ~/Library/Application Support/Freefall/brain.json, and offers a --brain flag to skip the Swift app build.

## Facts
- Project located at /Users/davec/Work/freefall
- scripts/install.sh line 4: Python brain in .venv + Freefall.app (release build)
- Line 6: --brain flag installs only Python brain (no Swift build)
- Line 18: brain lives at ~/Library/Application Support/Freefall/brain.json
- Line 29: --brain sets APP_BUILD=0
- Line 44-45: step "Python brain (.venv)"
- Line 47: UV detected via command -v uv
- Line 65: requires Python 3.11 or newer
- Line 78: uses $UV pip install --python "$VENV/bin/python" -e "$TARGET"
- Line 80: fallback to "$VENV/bin/python" -m pip install
- Line 82: validates import via freefall.cli --version
- Line 109: make brain runs the brain by hand

## Concepts
- shell script
- Python virtual environment
- uv package manager
- pip install
- Freefall app
- brain.json
- installation script

## Files
- `/Users/davec/Work/freefall/scripts/install.sh`

_Importance: 4 · Confidence: 1_
