---
type: CommandRun
title: Verified PIL installation and Python environment across app and BrainProcess
description: Terminal diagnostic in /Users/davec/Work/freefall
resource: agentmemory://observation/obs_mxvzqjwo_26010ccdc4c6
tags: ["Python virtual environment", "PIL/Pillow", "environment variables", "process environment", "commandrun"]
timestamp: 2026-12-20T15:18:24.072409+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A terminal command confirmed PIL/Pillow 13.0.0 is installed in the project's Python 3.13 virtualenv, while the running app process uses a separate Hermes-managed Python 3.14 environment via PYTHONPATH. The inspection of BrainProcess.swift revealed how environment variables are propagated to child processes through baseEnvironment and BrainLaunch.childEnvironment, highlighting a potential interpreter mismatch between the dev environment and the running app.

## Facts
- PIL and pillow-13.0.0.dist-info are present in .venv/lib/python3.13/site-packages
- Running app process (PID 40167) has PYTHONPATH pointing to a Hermes venv at python3.14/site-packages, different from the project .venv (python3.13)
- app/Sources/FreefallClient/BrainProcess.swift line 44 sets baseEnvironment from ProcessInfo.processInfo.environment
- BrainProcess.swift line 246 calls BrainLaunch.childEnvironment(base:keys:ownerToken:) to assign p.environment for child processes

## Concepts
- Python virtual environment
- PIL/Pillow
- environment variables
- process environment

## Files
- `/Users/davec/Work/freefall/.venv/lib/python3.13/site-packages`
- `app/Sources/FreefallClient/BrainProcess.swift`

_Importance: 5 · Confidence: 1_
