---
type: CommandRun
title: Inspected Freefall shell install scripts and scripts/install.sh
description: Ran wc -l and sed on scripts/install.sh in /Users/davec/Work/freefall
resource: agentmemory://observation/obs_mxvzlh2w_23a5e2926d82
tags: ["shell script", "installation script", "Python virtual environment", "uv package manager", "macOS app build", "commandrun"]
timestamp: 2026-12-20T15:14:27.128953+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

The agent listed line counts for Freefall's shell scripts and printed the first 120 lines of scripts/install.sh. This script bootstraps a fresh clone into a working Freefall.app, setting up a Python brain in .venv and optionally building the app bundle. It requires macOS 14+, Swift 6 tooling, and Python 3.11+, and writes a brain.json config under ~/Library/Application Support/Freefall.

## Facts
- Command: cd /Users/davec/Work/freefall && wc -l scripts/install.sh app/scripts/*.sh 2>/dev/null; echo ---; sed -n '1,120p' scripts/install.sh
- scripts/install.sh is 112 lines; all listed shell scripts total 712 lines
- install.sh supports flags: --debug, --brain, --open, -h/--help
- Requires macOS 14 or newer, Swift 6 Command Line Tools, and Python 3.11 or newer
- Creates .venv in project folder, installs pinned dependencies only, nothing system-wide
- Writes ~/Library/Application Support/Freefall/brain.json to tell the app where its brain lives
- Prefers Python 3.12 or 3.13 for on-device speech because no 3.14 wheels exist yet; falls back to uv or python3 venv

## Concepts
- shell script
- installation script
- Python virtual environment
- uv package manager
- macOS app build

## Files
- `scripts/install.sh`
- `app/scripts/bundle.sh`
- `app/scripts/draw-shots.sh`
- `app/scripts/e2e_background.sh`
- `app/scripts/e2e_guide.sh`
- `app/scripts/e2e_update.sh`
- `app/scripts/local-identity.sh`
- `app/scripts/test.sh`
- `app/scripts/ui-shots.sh`

_Importance: 4 · Confidence: 1_
