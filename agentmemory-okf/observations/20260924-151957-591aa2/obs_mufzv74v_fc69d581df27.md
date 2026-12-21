---
type: CommandRun
title: Reset macOS Terminal TCC approval status
description: Terminal command executed to clear Terminal's TCC approval status
resource: agentmemory://observation/obs_mufzv74v_fc69d581df27
tags: ["macOS TCC", "tccutil", "Terminal permissions", "privacy approval reset", "commandrun"]
timestamp: 2026-09-24T20:38:34.972922+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 5
confidence: 1
---
# Summary

The command reset all approval status for macOS Terminal using tccutil. This can clear privacy and accessibility-related approval prompts associated with Terminal. The command completed successfully with exit code 0.

## Facts
- Command: sudo tccutil reset All com.apple.Terminal
- Output: Successfully reset All approval status for com.apple.Terminal
- Command printed "done" and exited with code 0

## Concepts
- macOS TCC
- tccutil
- Terminal permissions
- privacy approval reset

_Importance: 5 · Confidence: 1_
