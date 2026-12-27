---
type: CommandRun
title: File copy blocked by macOS compressed dataless files
description: imgtagplus project directory
resource: agentmemory://observation/obs_muo0dy8e_6de49bd4186e
tags: ["macOS compressed files", "dataless files", "extended attributes", "resource deadlock", "commandrun"]
timestamp: 2026-09-30T11:15:19.308204+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

A copy of README.md to /tmp failed with a macOS "Resource deadlock avoided" error because the source files carry compressed,dataless flags. The subsequent ls -lO confirmed all three project files share these compressed,dataless attributes and extended attributes, explaining the copy failure.

## Facts
- cp README.md /tmp/itp_readme.md failed: fcopyfile failed Resource deadlock avoided
- README.md, SPEC.md, and package.json all carry compressed,dataless flags and extended attributes (@)
- File sizes: README.md 6539 bytes, SPEC.md 4337 bytes, package.json 802 bytes
- All files dated Sep 28 14:03, owner davec staff, in /Users/davec/Desktop/DXF/imgtagplus
- Command exit code was 0 because ls ran after cp via semicolon separator

## Concepts
- macOS compressed files
- dataless files
- extended attributes
- resource deadlock

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/README.md`
- `/Users/davec/Desktop/DXF/imgtagplus/SPEC.md`
- `/Users/davec/Desktop/DXF/imgtagplus/package.json`

_Importance: 5 · Confidence: 1_
