---
type: CommandRun
title: TCC code requirement mismatch for ai.freefall.app
description: grep of /tmp/tcc.log for code signing requirement failures
resource: agentmemory://observation/obs_mxxs19ce_daeb2a233e1b
tags: ["macOS TCC (Transparency, Consent, Control)", "code signing requirement mismatch", "kTCCServiceAccessibility", "tccd log analysis", "commandrun"]
timestamp: 2026-12-21T21:18:19.022446+00:00
source: agentmemory
session_id: local-bf35ba2057fb3b688515c5222eff2989cc2efae4bdcd7dcb3401fec94ab9394f
importance: 5
confidence: 1
---
# Summary

A terminal command was run to inspect TCC (Transparency, Consent, Control) logs on macOS. It found repeated "Failed to match existing code requirement" errors for ai.freefall.app across Accessibility, Microphone, and SystemPolicyAllFiles services, indicating code signature mismatches preventing TCC authorization.

## Facts
- Command searched /tmp/tcc.log for "Failed to match existing code requirement" entries for subject ai.freefall.app
- 4 occurrences each for kTCCServiceAccessibility and kTCCServiceMicrophone, 1 occurrence for kTCCServiceSystemPolicyAllFiles
- Certificate leaf hash: 343e353f3032d30b9eab3fcd7dc69985253b88fe
- Exit code 0, no error; output captured via terminal tool with tool_call_id chatcmpl-tool-a1ab2d4aa14ab00d

## Concepts
- macOS TCC (Transparency, Consent, Control)
- code signing requirement mismatch
- kTCCServiceAccessibility
- tccd log analysis

## Files
- `/tmp/tcc.log`

_Importance: 5 · Confidence: 1_
