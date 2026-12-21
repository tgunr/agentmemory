---
type: CommandRun
title: Failed find/sed command on macOS Mail directory
description: Terminal command to enumerate ~/Library/Mail directories failed due to sed delimiter error
resource: agentmemory://observation/obs_mue6godt_ab5dfb4c2272
tags: ["shell command", "find", "sed", "macOS Mail directory", "~/Library/Mail", "commandrun"]
timestamp: 2026-09-23T14:07:42.446522+00:00
source: agentmemory
session_id: 20260923_090704_b595f0
importance: 2
confidence: 1
---
# Summary

A terminal command attempted to list directories up to four levels deep under ~/Library/Mail and pipe them through sed to prepend a leading slash, but sed rejected the '#' delimiter in the substitute expression, producing a \"bad flag\" error. The command did not successfully enumerate the Mail application directory structure.

## Facts
- Command: find ~/Library/Mail -maxdepth 4 -type d 2>/dev/null | sed 's#^#/##' | head -120
- Error: sed: 1: \"s#^#/##\n\": bad flag in substitute command: '#'
- Exit code: 0
- Timeout: 15 seconds
- Target path: ~/Library/Mail

## Concepts
- shell command
- find
- sed
- macOS Mail directory
- ~/Library/Mail

## Files
- `~/Library/Mail`

_Importance: 2 · Confidence: 1_
