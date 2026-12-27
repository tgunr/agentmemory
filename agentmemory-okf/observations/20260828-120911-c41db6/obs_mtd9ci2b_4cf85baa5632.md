---
type: CommandRun
title: Check running Hermes desktop process
description: ps matched one Hermes.app process
resource: agentmemory://observation/obs_mtd9ci2b_4cf85baa5632
tags: ["process inspection", "Hermes desktop app", "commandrun"]
timestamp: 2026-08-28T18:00:57.969224+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 2
confidence: 1
---
# Summary

Ran ps to determine whether the Hermes desktop app is currently running. One matching process exists with PID 5749 under the release mac-arm64 app bundle.

## Facts
- Command queried processes with command names ending in `MacOS/Hermes`
- Found PID 5749 at /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes
- Command exited with code 0

## Concepts
- process inspection
- Hermes desktop app

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes`

_Importance: 2 · Confidence: 1_
