---
type: file_edit
title: Patched macos-integrations skill trigger description
description: Expanded Finder automation trigger with TCC/BTT/osascript pitfalls
resource: agentmemory://observation/obs_mwzffgid_43a85a5e5123
tags: ["skill management", "macOS integrations", "Finder automation", "TCC permissions", "BetterTouchTool triggers", "osascript subprocess pattern", "file_edit"]
timestamp: 2026-11-27T20:21:16.501740+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 5
confidence: 1
---
# Summary

The macos-integrations skill was updated to make its Finder automation trigger more specific, adding implementation pitfalls related to TCC permissions, BetterTouchTool trigger JSON, and osascript subprocess usage. This should help future trigger matching and avoid rediscovering those integration details.

## Facts
- skill_manage patched the macos-integrations skill successfully.
- One operation was applied with no errors.
- The Finder move/categorize trigger row now references finder-automation pitfalls: TCC for Swift .app bundles, BTT trigger JSON, and osascript subprocess pattern.
- Previously the same trigger row referenced only finder-automation.
- No file path was returned by the patch operation.

## Concepts
- skill management
- macOS integrations
- Finder automation
- TCC permissions
- BetterTouchTool triggers
- osascript subprocess pattern

_Importance: 5 · Confidence: 1_
