---
type: CommandRun
title: Terminal check for calendar tools and Hermes skills directory
description: Ran which/ls commands to locate gws/gcalcli/khal and list ~/.hermes/skills contents
resource: agentmemory://observation/obs_mxxvq9xo_f1f108285487
tags: ["terminal command execution", "Hermes skills directory", "calendar tool availability check", "gcalcli", "khal", "gws", "commandrun"]
timestamp: 2026-12-21T23:01:45.036730+00:00
source: agentmemory
session_id: local-a7f2ae7558e683e24662e032dfedd4a2285a75ea92e0e3fd3e6df755d83ac457
importance: 3
confidence: 1
---
# Summary

A terminal command checked for the presence of calendar/sync tools (gws, gcalcli, khal) and listed the Hermes skills directory. None of the calendar tools are installed, but ~/.hermes/skills exists and contains many skill folders, suggesting an investigation into available automation/integration capabilities.

## Facts
- Command: which gws gcalcli khal 2>/dev/null; ls -d ~/.config/gcalcli* ~/.hermes/skills 2>/dev/null; ls ~/.hermes/skills 2>/dev/null | head -30
- Exit code: 0, status: ok, no error
- None of gws, gcalcli, khal are installed in PATH (no output from which)
- ~/.config/gcalcli* does not exist; ~/.hermes/skills exists at /home/davec/.hermes/skills
- .hermes/skills contains 30+ skill directories including agent-memory-infrastructure, gcalcli-related tools, email, github, health, inference-sh, integrations, and more
- Task ID: cron:579965e2d62f:130e2d402e9747f18101f12fa91f6221, duration: 4010ms

## Concepts
- terminal command execution
- Hermes skills directory
- calendar tool availability check
- gcalcli
- khal
- gws

## Files
- `/home/davec/.hermes/skills`

_Importance: 3 · Confidence: 1_
