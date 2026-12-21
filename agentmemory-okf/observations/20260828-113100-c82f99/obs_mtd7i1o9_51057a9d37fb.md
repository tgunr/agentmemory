---
type: Observation
title: Memory entry replaced: macOS Tahoe beta crash notes
description: post_tool_call hook via memory tool, replace action
resource: agentmemory://observation/obs_mtd7i1o9_51057a9d37fb
tags: ["macOS beta incompatibility", "Apple Metal GPU crash", "DMG Info.plist verification", "memory entry replacement", "observation"]
timestamp: 2026-08-28T17:09:17.423540+00:00
source: agentmemory
session_id: 20260828_113100_c82f99
importance: 5
confidence: 1
---
# Summary

The memory tool performed a replace action on an entry documenting macOS Tahoe dev beta issues. The updated entry retains GPU crash diagnostics and DMG verification guidance while removing outdated project-system schema details. Memory is now at 83% capacity across 8 entries.

## Facts
- Host identified as macOS 27.0 Tahoe dev beta (26A5378n)
- Bundled-Chromium apps crash on Apple Metal GPU; com.apple.appkit.xpc.openAndSavePanelService segfaults
- App crashes on launch/open should be treated as macOS-beta incompatibility
- Verify app versions/URLs concretely by mounting DMG and reading Info.plist, not vendor notes
- Removed section about Two project systems (projects.yaml vs projects.db) from the entry
- Memory usage: 83% — 1,836/2,200 chars, 8 entries total

## Concepts
- macOS beta incompatibility
- Apple Metal GPU crash
- DMG Info.plist verification
- memory entry replacement

## Files
- `memory`

_Importance: 5 · Confidence: 1_
