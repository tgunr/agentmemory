---
type: CommandRun
title: Kill, re-sign, quarantine-remove, and restart Hermes.app via SSH
description: Executed on pro.local with 180s timeout
resource: agentmemory://observation/obs_mvulhmsw_2bbdb4c573fb
tags: ["macOS code signing", "quarantine attribute", "process management", "SSH remote execution", "commandrun"]
timestamp: 2026-10-30T06:32:22.445075+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 5
confidence: 1
---
# Summary

The command SSH'd into pro.local, identified and killed the Hermes main process (PID 31893), then ad-hoc code-signed /Applications/Hermes.app, removed the com.apple.quarantine extended attribute, relaunched the app, and verified a new process (PID 43895) was running after an 8-second wait. All steps completed successfully with exit code 0.

## Facts
- SSH target host: pro.local
- Hermes app path: /Applications/Hermes.app
- Original main process PID: 31893
- Process killed with kill -9
- Ad-hoc code signing applied: codesign --force --deep --sign -
- Quarantine attribute removed: xattr -dr com.apple.quarantine
- App relaunched with open -a
- New process confirmed after 8s sleep: PID 43895
- Command exit code: 0, no errors

## Concepts
- macOS code signing
- quarantine attribute
- process management
- SSH remote execution

## Files
- `/Applications/Hermes.app`

_Importance: 5 · Confidence: 1_
