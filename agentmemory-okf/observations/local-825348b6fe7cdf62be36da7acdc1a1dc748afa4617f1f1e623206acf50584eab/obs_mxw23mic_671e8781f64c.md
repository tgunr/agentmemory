---
type: CommandRun
title: Inspected install script and confirmed Freefall.app build artifacts exist
description: Ran sed on scripts/install.sh and listed app/build/
resource: agentmemory://observation/obs_mxw23mic_671e8781f64c
tags: ["shell script", "macOS app build", "Python virtual environment", "ad-hoc signing", "commandrun"]
timestamp: 2026-12-20T16:24:33.204469+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A terminal command displayed the install script header and verified build outputs. The output confirms scripts/install.sh orchestrates a Python brain (.venv) plus a Swift app build, and that app/build/ already contains Freefall.app, FixtureApp.app, and the freefall-client binary, indicating a recent successful build.

## Facts
- Command displayed scripts/install.sh lines 1-45 showing the build workflow and options
- Install script supports --debug, --brain, --open flags and FREEFALL_SIGNING=adhoc env var
- Requirements: macOS 14+, Command Line Tools (Swift 6), Python 3.11+ or uv
- Dependencies install into .venv; app config writes to ~/Library/Application Support/Freefall/brain.json
- /Applications/Freefall.app exists (drwxr-xr-x, 3 items, dated Dec 17)
- app/build/ contains FixtureApp.app, freefall-client (5,728,272 bytes), and Freefall.app, all dated Dec 20 10:21

## Concepts
- shell script
- macOS app build
- Python virtual environment
- ad-hoc signing

## Files
- `scripts/install.sh`
- `app/build/`

_Importance: 5 · Confidence: 1_
