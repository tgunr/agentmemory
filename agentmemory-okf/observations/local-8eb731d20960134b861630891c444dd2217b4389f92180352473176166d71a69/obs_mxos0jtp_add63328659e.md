---
type: Error
title: File search failed with ripgrep error
description: Search pattern 'render-state|PanelWebcache|thumbs' failed in /Users/davec/Desktop/DXF
resource: agentmemory://observation/obs_mxos0jtp_add63328659e
tags: ["ripgrep error", "resource deadlock avoided", "os error 11", "filesystem contention", "error"]
timestamp: 2026-12-15T14:07:50.365010+00:00
source: agentmemory
session_id: local-8eb731d20960134b861630891c444dd2217b4389f92180352473176166d71a69
importance: 3
confidence: 1
---
# Summary

An attempt to search the DXF directory for specific patterns failed due to OS-level resource deadlock errors during the ripgrep execution. This prevented the search from completing and likely indicates filesystem contention or issues with accessing build artifacts/bundles.

## Facts
- ripgrep (rg) encountered 'Resource deadlock avoided (os error 11)' across multiple paths.
- Errors occurred in build directories, .app bundles, .xcodeproj files, and node_modules.
- Search pattern was: render-state|PanelWebcache|thumbs

## Concepts
- ripgrep error
- resource deadlock avoided
- os error 11
- filesystem contention

## Files
- `/Users/davec/Desktop/DXF`

_Importance: 3 · Confidence: 1_
