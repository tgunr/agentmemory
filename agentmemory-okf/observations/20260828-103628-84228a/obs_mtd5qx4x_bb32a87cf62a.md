---
type: CommandRun
title: macOS package script missing in desktop workspace
description: Process proc_f03ace39d212 wait completed after npm packaging command failed
resource: agentmemory://observation/obs_mtd5qx4x_bb32a87cf62a
tags: ["npm workspace scripts", "macOS packaging", "missing npm script", "build failure", "commandrun"]
timestamp: 2026-08-28T16:20:12.220892+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 4
confidence: 1
---
# Summary

A process running the macOS packaging command in the desktop app directory exited, but npm said the package:mac lifecycle script was missing. This blocks macOS packaging and suggests the package.json or workspace script configuration needs inspection before rerunning.

## Facts
- Process proc_f03ace39d212 exited with completion_reason exited.
- Command ran: cd "$HOME/.hermes/hermes-agent/apps/desktop" && npm run package:mac 2>&1 | tail -n 8.
- npm reported Lifecycle script package:mac failed with error: Missing script: "package:mac".
- The failing workspace was hermes@0.17.0 at /Users/davec/.hermes/hermes-agent/apps/desktop.
- The reported exit_code was 0, while npm's lifecycle script status was failure.
- Requested wait 240s was clamped to configured limit 180s.

## Concepts
- npm workspace scripts
- macOS packaging
- missing npm script
- build failure

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop`

_Importance: 4 · Confidence: 1_
