---
type: CommandRun
title: TCC log inspection for Freefall app access requests
description: Terminal command queried com.apple.TCC subsystem logs for ai.freefall.app
resource: agentmemory://observation/obs_mxxs0h0h_04bdf2310d1d
tags: ["macOS TCC", "TCCAccessRequest", "tccd", "unified logging", "com.apple.replayd", "commandrun"]
timestamp: 2026-12-21T21:17:42.305324+00:00
source: agentmemory
session_id: local-bf35ba2057fb3b688515c5222eff2989cc2efae4bdcd7dcb3401fec94ab9394f
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to inspect macOS TCC (Transparency, Consent, and Control) logs for the Freefall app. The output shows ai.freefall.app making TCCAccessRequest calls, with access checks also performed by com.apple.replayd, though no explicit allow/deny results were captured in the filtered output. This indicates the app is requesting system permissions but the final authorization decision was not visible in the sampled log lines.

## Facts
- Command searched macOS unified logs for TCC subsystem entries matching "freefall" over the last 60 minutes
- ai.freefall.app (pid 24257, binary /Applications/Freefall.app/Contents/MacOS/Freefall) attempted TCCAccessRequest at 2026-12-21 15:03:35
- TCC access checks were also initiated by com.apple.replayd (pid 14761) for accessor ai.freefall.app
- Log entries include AUTHREQ_ATTRIBUTION, AUTHREQ_SUBJECT, and staticCode resolution for identifier ai.freefall.app
- No explicit RESULT/denied/granted/auth_value lines were captured in the first filter stage
- Command completed successfully in 26968 ms with no error

## Concepts
- macOS TCC
- TCCAccessRequest
- tccd
- unified logging
- com.apple.replayd

## Files
- `/Applications/Freefall.app/Contents/MacOS/Freefall`

_Importance: 4 · Confidence: 1_
