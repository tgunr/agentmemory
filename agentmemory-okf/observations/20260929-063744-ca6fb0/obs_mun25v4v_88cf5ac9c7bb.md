---
type: file_edit
title: Add --color-names flag to dxf-colorize
description: Patch inserted early-exit handling for color name display
resource: agentmemory://observation/obs_mun25v4v_88cf5ac9c7bb
tags: ["command-line argument handling", "early exit pattern", "matplotlib", "file_edit"]
timestamp: 2026-09-29T19:17:15.099970+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 4
confidence: 1
---
# Summary

A patch added a new --color-names feature to dxf-colorize that imports matplotlib and displays color name tables before exiting, inserted after argument parsing but before help/input checks.

## Facts
- Added 5 lines to /Users/davec/usr/bin/dxf-colorize at line 347
- New code handles args.color_names by importing matplotlib and calling show_color_names, then sys.exit(0)
- Inserted between ap.parse_args() and the showhelp/input validation block

## Concepts
- command-line argument handling
- early exit pattern
- matplotlib

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 4 · Confidence: 1_
