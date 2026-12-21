---
type: CommandRun
title: Listed empty macOS TCC directory
description: Checked /Library/Application Support/com.apple.TCC/ for TCC entries
resource: agentmemory://observation/obs_mug09nfc_1dbbe51ec8eb
tags: ["macOS TCC", "Transparency Consent and Control", "system permissions", "commandrun"]
timestamp: 2026-09-24T20:49:49.269723+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 4
confidence: 1
---
# Summary

The agent ran a terminal command to inspect the macOS TCC (Transparency, Consent, and Control) directory at /Library/Application Support/com.apple.TCC/. The directory returned "total 0", indicating it contains no files or entries. This suggests no TCC permission records are stored in that location.

## Facts
- Executed: ls -la /Library/Application Support/com.apple.TCC/ 2>/dev/null | head -10
- Output: total 0 (directory is empty)
- Exit code: 0, no errors

## Concepts
- macOS TCC
- Transparency Consent and Control
- system permissions

## Files
- `/Library/Application Support/com.apple.TCC/`

_Importance: 4 · Confidence: 1_
