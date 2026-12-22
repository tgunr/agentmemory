---
type: CommandRun
title: TCC log analysis reveals code requirement mismatches
description: Ran log show on com.apple.TCC subsystem for last 90 minutes
resource: agentmemory://observation/obs_mxxs15pf_095786fb7e0a
tags: ["TCC (Transparency, Consent, Control)", "code signing requirement mismatches", "macOS permissions", "ai.freefall.app", "commandrun"]
timestamp: 2026-12-21T21:18:14.307812+00:00
source: agentmemory
session_id: local-bf35ba2057fb3b688515c5222eff2989cc2efae4bdcd7dcb3401fec94ab9394f
importance: 5
confidence: 1
---
# Summary

A terminal command extracted macOS TCC logs from the last 90 minutes and identified multiple code requirement mismatches across accessibility, microphone, and all-files services, plus 9 mismatches specifically tied to ai.freefall.app, indicating potential TCC permission or code signing issues affecting that application.

## Facts
- /tmp/tcc.log contains 116,819 lines of TCC subsystem logs
- 4 code-requirement mismatches for kTCCServiceAccessibility
- 4 code-requirement mismatches for kTCCServiceMicrophone
- 1 code-requirement mismatch for kTCCServiceSystemPolicyAllFiles
- 9 occurrences of "Failed to match existing code requirement for subject ai.freefall.app"
- Command completed successfully with exit code 0

## Concepts
- TCC (Transparency, Consent, Control)
- code signing requirement mismatches
- macOS permissions
- ai.freefall.app

## Files
- `/tmp/tcc.log`

_Importance: 5 · Confidence: 1_
