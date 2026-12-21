---
type: CommandRun
title: ls on Desktop denied by macOS permissions
description: Attempted to list /Users/davec/Desktop/ from terminal
resource: agentmemory://observation/obs_mufzu759_bbe55ce1f1ae
tags: ["macOS TCC permissions", "Operation not permitted", "terminal directory listing", "sandbox restrictions", "commandrun"]
timestamp: 2026-09-24T20:37:48.329395+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 2
confidence: 1
---
# Summary

The agent tried to list the user's Desktop directory and was blocked with "Operation not permitted", a macOS TCC privacy restriction on Desktop access. This means Desktop contents are inaccessible from this terminal session unless Full Disk Access or Files-and-Folders permission is granted.

## Facts
- Command run: ls -la /Users/davec/Desktop/
- Output: "ls: /Users/davec/Desktop/: Operation not permitted"
- cwd was /Users/davec; reported exit_code 0 despite the error
- Indicates macOS TCC privacy protection blocking Desktop folder access for the terminal process

## Concepts
- macOS TCC permissions
- Operation not permitted
- terminal directory listing
- sandbox restrictions

## Files
- `/Users/davec/Desktop/`

_Importance: 2 · Confidence: 1_
