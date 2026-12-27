---
type: CommandRun
title: Hermes env and project list verification across directories
description: Terminal check of HERMES_* variables and `hermes project list` from three working directories
resource: agentmemory://observation/obs_mxyhj5mr_2c88a76cc9a5
tags: ["Hermes configuration and profiles", "environment variables HERMES_HOME / HERMES_REAL_HOME / HERMES_SESSION_PROFILE", "project listing discovery", "terminal execution", "commandrun"]
timestamp: 2026-12-22T09:12:04.419897+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 2
confidence: 1
---
# Summary

A terminal command inspected the shell environment and tested `hermes project list` from three different directories. All invocations consistently reported the single project "freefall" with one folder, confirming project discovery is location-independent and the development profile resolves correctly.

## Facts
- Command ran with exit code 0 and no errors (duration ~8.7s).
- HERMES_HOME=/Users/davec/.hermes/profiles/develop and HERMES_REAL_HOME=/Users/davec.
- HERMES_SESSION_PROFILE=develop and HERMES_GATEWAY_PROFILE_PIN=1.
- `hermes project list` output "freefall Freefall [1 folder(s)]" identically from current cwd (/Users/davec/.hermes/hermes-agent/apps/desktop/dist/assets), from /Users/davec, and from ~/.hermes/hermes-agent.

## Concepts
- Hermes configuration and profiles
- environment variables HERMES_HOME / HERMES_REAL_HOME / HERMES_SESSION_PROFILE
- project listing discovery
- terminal execution

## Files
- `/Users/davec/.hermes/profiles/develop`

_Importance: 2 · Confidence: 1_
