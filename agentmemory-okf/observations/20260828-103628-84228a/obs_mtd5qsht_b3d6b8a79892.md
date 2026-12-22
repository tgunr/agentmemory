---
type: CommandRun
title: Background macOS app packaging started
description: npm run package:mac in desktop app directory
resource: agentmemory://observation/obs_mtd5qsht_b3d6b8a79892
tags: ["macOS app packaging", "npm scripts", "background process", "desktop application build", "commandrun"]
timestamp: 2026-08-28T16:20:06.203615+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 5
confidence: 1
---
# Summary

A background npm process was launched to package the Hermes desktop application for macOS. The process runs with PID 23385 under session proc_f03ace39d212, and output is monitored for the "packaged Hermes.app" pattern to trigger a notification when packaging completes.

## Facts
- Command: cd "$HOME/.hermes/hermes-agent/apps/desktop" && npm run package:mac 2>&1 | tail -n 8
- Background process started with PID 23385 and session ID proc_f03ace39d212
- Exit code 0 with no error; timeout set to 300 seconds
- Output watch pattern: "packaged Hermes.app" for completion notification

## Concepts
- macOS app packaging
- npm scripts
- background process
- desktop application build

## Files
- `$HOME/.hermes/hermes-agent/apps/desktop`

_Importance: 5 · Confidence: 1_
