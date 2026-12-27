---
type: CommandRun
title: Explored StatusBarSegments and cache hit rendering in appChrome.tsx
description: grep search in ~/.hermes/hermes-agent/ui-tui/src/components/appChrome.tsx
resource: agentmemory://observation/obs_munyhpjk_97cc81603307
tags: ["Terminal UI status bar", "cache hit percentage display", "TypeScript interface", "commandrun"]
timestamp: 2026-09-30T10:22:15.438290+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 4
confidence: 1
---
# Summary

A terminal grep command located the StatusBarSegments interface and statusBarSegments function in appChrome.tsx, revealing how the cache hit percentage is conditionally rendered in the TUI status bar based on terminal width and usage metrics.

## Facts
- File ui-tui/src/components/appChrome.tsx defines StatusBarSegments interface at line 341 with cacheHit: boolean field at line 344
- statusBarSegments(cols: number) function at line 354 sets cacheHit when terminal width w >= 96
- fits() function is used to conditionally render status bar segments based on available terminal width (lines 657-702)
- cacheHitText is derived from usage.cache_hit_pct and displayed when segs.cacheHit is true and width permits (line 676)

## Concepts
- Terminal UI status bar
- cache hit percentage display
- TypeScript interface

## Files
- `ui-tui/src/components/appChrome.tsx`

_Importance: 4 · Confidence: 1_
