---
type: CommandRun
title: Attempted directory listing of Desktop
description: Listing files in /Users/davec/Desktop/ via terminal
resource: agentmemory://observation/obs_mufzf1ob_0b382db4fd74
tags: ["file system permissions", "macOS TCC", "privilege escalation", "commandrun"]
timestamp: 2026-09-24T20:26:01.400978+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 2
confidence: 1
---
# Summary

The user attempted to list files on the Desktop directory using sudo. The operation was denied by the operating system, likely due to macOS TCC (Transparency, Consent, and Control) restrictions on Desktop access.

## Facts
- Command: sudo ls -la /Users/davec/Desktop/ 2&>1 | head -20
- Error: ls: /Users/davec/Desktop/: Operation not permitted
- Exit code: 0 (despite the error message)

## Concepts
- file system permissions
- macOS TCC
- privilege escalation

## Files
- `/Users/davec/Desktop/`

_Importance: 2 · Confidence: 1_
