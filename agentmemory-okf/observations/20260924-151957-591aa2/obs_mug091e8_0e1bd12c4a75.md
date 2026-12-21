---
type: CommandRun
title: Reset macOS TCC permissions for com.apple.sshd-session
description: Ran tccutil reset All for SSH session daemon; exit code 0
resource: agentmemory://observation/obs_mug091e8_0e1bd12c4a75
tags: ["macOS TCC permissions", "tccutil", "com.apple.sshd-session", "システム権限リセット", "commandrun"]
timestamp: 2026-09-24T20:49:20.717998+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 4
confidence: 1
---
# Summary

Executed a macOS system command to reset all Transparency, Consent, and Control (TCC) permissions for com.apple.sshd-session, suppressing stderr. The command completed successfully, indicating TCC state for the SSH session daemon was cleared without error.

## Facts
- Command: sudo tccutil reset All com.apple.sshd-session 2>/dev/null; echo "done"
- Exit code: 0
- Output: done
- Scope: All TCC permission categories reset for bundle ID com.apple.sshd-session

## Concepts
- macOS TCC permissions
- tccutil
- com.apple.sshd-session
- システム権限リセット

_Importance: 4 · Confidence: 1_
