---
type: CommandRun
title: Set macOS signing identity in hermes config
description: hermes config set desktop.macos_signing_identity
resource: agentmemory://observation/obs_mxmb1x5e_eb98116c0663
tags: ["hermes config", "macOS code signing", "Developer ID", "commandrun"]
timestamp: 2026-12-13T20:37:28.466384+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

Ran a hermes config command to set the desktop macOS signing identity to a specific Developer ID, then read it back to verify persistence. The operation succeeded and the value was stored correctly in the user's hermes config file.

## Facts
- Set desktop.macos_signing_identity = Developer ID Application: David Carlton (BG856GB4D8) in /Users/davec/.hermes/config.yaml
- Read-back confirmed the value: Developer ID Application: David Carlton (BG856GB4D8)
- Command exit code: 0, duration: 3631ms

## Concepts
- hermes config
- macOS code signing
- Developer ID

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
