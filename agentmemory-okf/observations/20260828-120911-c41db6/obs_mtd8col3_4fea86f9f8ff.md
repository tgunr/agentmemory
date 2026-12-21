---
type: CommandRun
title: Restart Hermes desktop app on macOS
description: Terminal command to kill and relaunch Hermes.app
resource: agentmemory://observation/obs_mtd8col3_4fea86f9f8ff
tags: ["macOS app bundle", "process management", "pgrep", "Hermes desktop application", "commandrun"]
timestamp: 2026-08-28T17:33:06.805480+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

A terminal command was executed to restart the Hermes desktop application on macOS by killing existing processes (PID 85731 and any matching Hermes.app processes), opening the app bundle, and verifying it launched. The command failed with exit code 255 and produced no output, suggesting the app did not start successfully or the application path was inaccessible.

## Facts
- Command killed PID 85731 and all processes matching the Hermes.app binary pattern
- Attempted to open Hermes.app at /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app
- Command exited with code 255 indicating failure
- No output was captured from the command
- Used pgrep to locate Hermes processes by binary name pattern

## Concepts
- macOS app bundle
- process management
- pgrep
- Hermes desktop application

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app`

_Importance: 5 · Confidence: 1_
