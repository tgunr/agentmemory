---
type: CommandRun
title: macOS build started for Hermes desktop app
description: npm run dist:mac executed in background with PID 26964
resource: agentmemory://observation/obs_mtd5rcmy_f0fe8d38bacc
tags: ["macOS build", "npm run dist:mac", "background process", "Hermes desktop app", "app packaging", "commandrun"]
timestamp: 2026-08-28T16:20:32.311846+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 5
confidence: 1
---
# Summary

A background macOS build process was initiated for the Hermes desktop application using npm run dist:mac. The process runs from the desktop app directory within the Hermes agent installation and will notify when "release/mac-arm64/Hermes.app built" is detected.

## Facts
- Command: cd "$HOME/.hermes/hermes-agent/apps/desktop" && npm run dist:mac 2>&1 | tail -n 15
- Background process started with PID 26964 and session ID proc_0a1196fd5fef
- Watch pattern: release/mac-arm64/Hermes.app built
- Timeout set to 420 seconds
- Exit code 0 indicates successful background process launch

## Concepts
- macOS build
- npm run dist:mac
- background process
- Hermes desktop app
- app packaging

## Files
- `$HOME/.hermes/hermes-agent/apps/desktop`
- `release/mac-arm64/Hermes.app`

_Importance: 5 · Confidence: 1_
