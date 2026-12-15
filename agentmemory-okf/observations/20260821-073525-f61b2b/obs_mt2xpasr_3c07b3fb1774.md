---
type: CommandRun
title: List application contents
description: Inspecting /Applications/iMCP.app/Contents/ directory structure
resource: agentmemory://observation/obs_mt2xpasr_3c07b3fb1774
tags: ["macOS application bundle", "Info.plist", "commandrun"]
timestamp: 2026-08-21T12:37:17.927834+00:00
source: agentmemory
session_id: 20260821_073525_f61b2b
importance: 2
confidence: 0.9
---
# Summary

The user ran a directory listing on the iMCP application contents to understand its internal structure. This is a preliminary step for investigating the app's components or executable location.

## Facts
- The application bundle contains Info.plist, PkgInfo, MacOS directory, and Resources directory.
- Directory structure follows standard macOS application bundle format.

## Concepts
- macOS application bundle
- Info.plist

## Files
- `/Applications/iMCP.app/Contents/Info.plist`
- `/Applications/iMCP.app/Contents/MacOS`
- `/Applications/iMCP.app/Contents/Resources`
- `/Applications/iMCP.app/Contents/PkgInfo`

_Importance: 2 · Confidence: 0.9_
