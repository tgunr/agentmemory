---
type: CommandRun
title: Inspected Freefall Makefile targets and build commands
description: Ran sed and grep on Makefile in /Users/davec/Work/freefall to list available targets
resource: agentmemory://observation/obs_mxvzlcr4_d9e9173d49f4
tags: ["Makefile", "build targets", "Python virtual environment", "macOS app bundling", "DMG installer", "Freefall project", "commandrun"]
timestamp: 2026-12-20T15:14:21.520567+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 3
confidence: 1
---
# Summary

The agent inspected the Freefall project's Makefile to understand its build system and available targets. The Makefile centralizes commands for building the macOS app with stable or ad-hoc signing, running the brain server and doctor/demo modes, creating and verifying DMG installers, running Python and Swift tests, and executing CI checks. All artifacts stay inside the project folder (.venv, app/build).

## Facts
- Working directory: /Users/davec/Work/freefall
- Makefile defines PY := .venv/bin/python and CLI := $(PY) -m freefall.cli
- Build targets include: app, app-debug, app-stable, app-adhoc, forget-signing, brain-only, open, brain, doctor, demo, dmg, dmg-check
- Test targets: test, test-python, test-swift, test-all
- Additional targets: ci, fmt, clean, bench-speed, bench-report, check-windows, check-linux, help
- Brain server runs on ws://127.0.0.1:8765 via $(CLI) serve
- App bundles are located at app/build/Freefall.app
- DMG creation via scripts/build_dmg.sh, verification via scripts/check_dmg.sh

## Concepts
- Makefile
- build targets
- Python virtual environment
- macOS app bundling
- DMG installer
- Freefall project

## Files
- `/Users/davec/Work/freefall/Makefile`

_Importance: 3 · Confidence: 1_
