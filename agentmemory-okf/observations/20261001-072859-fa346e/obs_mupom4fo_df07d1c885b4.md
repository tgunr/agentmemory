---
type: CommandRun
title: PrusaSlicer plugin init --help executed via terminal
description: Ran PrusaSlicer CLI on macOS to inspect plugin bundle initialization help
resource: agentmemory://observation/obs_mupom4fo_df07d1c885b4
tags: ["PrusaSlicer plugin development", "macOS CLI application invocation", "plugin init bundle_id", "commandrun"]
timestamp: 2026-10-01T15:21:17.553206+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to inspect the PrusaSlicer plugin initialization CLI help. The binary was referenced through a shell variable and invoked with plugin init --help, returning usage information for creating a plugin bundle with exit code 0. The command triggered a security scan flag due to nested executable analysis but was auto-approved.

## Facts
- Application path: /Applications/PrusaSlicer-3.0.0-alpha11.app/Contents/MacOS/PrusaSlicer
- Command assigned binary to variable A then invoked: "$A" plugin init --help
- Output shows help for "prusa-slicer-launcher plugin init [OPTIONS] [bundle_id]"
- Positional argument: bundle_id (ID of newly created plugin bundle)
- Option: -h/--help shows help message and exits
- Exit code: 0
- Command was flagged by security scan (HIGH nested executable body, incomplete nested command analysis) and auto-approved

## Concepts
- PrusaSlicer plugin development
- macOS CLI application invocation
- plugin init bundle_id

## Files
- `/Applications/PrusaSlicer-3.0.0-alpha11.app/Contents/MacOS/PrusaSlicer`

_Importance: 3 · Confidence: 1_
