---
type: file_edit
title: Renamed --solid-color to --color in dxf-colorize CLI
description: Tool: patch on /Users/davec/usr/bin/dxf-colorize
resource: agentmemory://observation/obs_mun3illf_16631b72e48f
tags: ["argparse CLI argument renaming", "hidden alias with dest and SUPPRESS", "file_edit"]
timestamp: 2026-09-29T19:55:08.880148+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 5
confidence: 1
---
# Summary

The dxf-colorize script's CLI was updated to expose `--color` as the public argument for solid fill/outline tint, while `--solid-color` remains available as a hidden alias mapped to the same destination. This preserves backward compatibility for scripts using the old flag while simplifying the user-facing interface.

## Facts
- Replaced the `--solid-color` argparse argument with `--color` as the primary flag
- `--solid-color` retained as a hidden alias with `dest='color'` and `argparse.SUPPRESS` help text
- Change occurred at lines 344-348 of /Users/davec/usr/bin/dxf-colorize
- Patch applied successfully; lint skipped (no linter for this file type)

## Concepts
- argparse CLI argument renaming
- hidden alias with dest and SUPPRESS

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 5 · Confidence: 1_
