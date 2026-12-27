---
type: CommandRun
title: Background macOS desktop app build started
description: npm run dist:mac in hermes-agent desktop app
resource: agentmemory://observation/obs_mtd6ph4s_100d878666dc
tags: ["Electron app packaging", "macOS build", "background process monitoring", "commandrun"]
timestamp: 2026-08-28T16:47:04.441964+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 5
confidence: 1
---
# Summary

A background build process was launched to package the Hermes desktop application for macOS using npm run dist:mac. The process runs under PID 98017 (session proc_755ef81b16c9) and output is monitored for the "app built, asar ready" notification pattern with a 420-second timeout.

## Facts
- Launched background command: cd "$HOME/.hermes/hermes-agent/apps/desktop" && npm run dist:mac 2>&1 | tail -n 6; echo "EXIT=$?"
- Process started: PID 98017, session ID proc_755ef81b16c9, exit code 0
- Watch pattern: "app built, asar ready" with 420 second timeout

## Concepts
- Electron app packaging
- macOS build
- background process monitoring

## Files
- `$HOME/.hermes/hermes-agent/apps/desktop`

_Importance: 5 · Confidence: 1_
