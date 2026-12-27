---
type: FileRead
title: Read freefall-client main.swift (lines 1-60)
description: Headless CLI entry point: Args parser and command usage docs
resource: agentmemory://observation/obs_mxxh6yff_bb3e91998566
tags: ["CLI argument parsing", "Swift command-line tool", "Freefall headless client", "fileread"]
timestamp: 2026-12-21T16:14:49.035842+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 3
confidence: 1
---
# Summary

Inspected the first 60 lines of the freefall-client CLI entry point. It documents the command surface and implements the Args parser that handles flags and key/value options. The file continues beyond line 60 and likely contains the main() dispatch logic.

## Facts
- File: /Users/davec/Work/freefall/app/Sources/freefall-client/main.swift (137 lines total, 6038 bytes)
- freefall-client is a headless Freefall client sharing the app stack but with no menu-bar UI
- Supported commands: connect, act, ax, locate, read, elements, overlay-demo, draw-shots, doctor, update
- Args struct parses argv into positional, options dict, and flags set; supports --key=value and --key value forms
- Flag names: overlay, drive-consent, json, no-capture, help, no-ax, sheet, in-app-frame, full-display, live, speak, rect
- Input modes: dry-run, background, drive, guide (default dry-run)
- connect accepts --brain URL, --mode, --target-app, --capture, --confirmations, --fps, --text, --overlay, --drive-consent, --once, --tts, --live options
- Read was truncated at line 60; remaining lines 61-137 not yet viewed

## Concepts
- CLI argument parsing
- Swift command-line tool
- Freefall headless client

## Files
- `/Users/davec/Work/freefall/app/Sources/freefall-client/main.swift`

_Importance: 3 · Confidence: 1_
