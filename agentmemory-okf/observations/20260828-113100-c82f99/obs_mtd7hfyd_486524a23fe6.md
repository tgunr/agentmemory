---
type: Error
title: Memory replace action failed: missing content
description: post_tool_call hook for memory tool
resource: agentmemory://observation/obs_mtd7hfyd_486524a23fe6
tags: ["memory tool replace", "macOS Tahoe beta incompatibility", "Chromium Metal GPU crash", "project hierarchy schema", "error"]
timestamp: 2026-08-28T17:08:49.280739+00:00
source: agentmemory
session_id: 20260828_113100_c82f99
importance: 3
confidence: 1
---
# Summary

A memory replace operation failed because the required content parameter was missing. The intended update recorded macOS Tahoe beta incompatibilities with bundled-Chromium apps and Metal GPU crashes, plus a note about diverging project storage systems (yaml vs db) needing hierarchy support.

## Facts
- Memory tool replace action returned error: "content is required for 'replace' action", success: false
- Intended new text documented macOS 27.0 Tahoe dev beta (26A5378n): bundled-Chromium apps crash on Apple Metal GPU, com.apple.appkit.xpc.openAndSavePanelService segfaults
- Guidance: treat app crashes on launch/open as macOS-beta incompatibility; verify versions via DMG mount + Info.plist, not vendor notes
- Old text also referenced two project systems: projects.yaml (CLI, parent nesting) vs projects.db (Desktop sidebar, flat schema, needs parent_id for hierarchy)

## Concepts
- memory tool replace
- macOS Tahoe beta incompatibility
- Chromium Metal GPU crash
- project hierarchy schema

## Files
- `memory`

_Importance: 3 · Confidence: 1_
