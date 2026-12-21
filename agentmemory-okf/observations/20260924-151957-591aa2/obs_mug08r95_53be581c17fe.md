---
type: CommandRun
title: Reset TCC permissions for com.apple.sshd
description: macOS terminal command executed via sudo
resource: agentmemory://observation/obs_mug08r95_53be581c17fe
tags: ["tccutil", "TCC permissions", "macOS permissions", "sshd", "commandrun"]
timestamp: 2026-09-24T20:49:07.571363+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 3
confidence: 1
---
# Summary

The user executed a macOS terminal command to reset all TCC (Transparency, Consent, and Control) permissions for the SSH daemon (com.apple.sshd) using tccutil. The command ran successfully with exit code 0 and printed "done". This clears system-level permission grants for sshd, likely to resolve permission-related issues with remote access or automation.

## Facts
- Command: sudo tccutil reset All com.apple.sshd 2>/dev/null; echo "done"
- Output: done
- Exit code: 0
- Error: null
- stderr was suppressed with 2>/dev/null

## Concepts
- tccutil
- TCC permissions
- macOS permissions
- sshd

_Importance: 3 · Confidence: 1_
