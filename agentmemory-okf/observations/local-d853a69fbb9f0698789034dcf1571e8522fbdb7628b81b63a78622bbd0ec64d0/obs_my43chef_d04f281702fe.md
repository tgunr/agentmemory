---
type: CommandRun
title: Inspect Music.app scripting dictionary via sdef
description: Queried class definitions from Apple Music's scripting dictionary
resource: agentmemory://observation/obs_my43chef_d04f281702fe
tags: ["sdef", "AppleScript", "Music.app", "scripting dictionary", "commandrun"]
timestamp: 2026-12-26T07:21:35.511056+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 3
confidence: 1
---
# Summary

The command queried Apple Music's scripting dictionary. It returned class and property definitions including audio CD playlist/track, browser window, encoder, and EQ preset. The captured output was truncated before the second requested range.

## Facts
- Ran sdef against /System/Applications/Music.app for lines 285-345 and 90-105.
- Visible output includes artwork, audio CD playlist, audio CD track, browser window, encoder, and EQ preset class definitions.
- The command completed successfully with no error.
- The captured output was truncated, so the later requested range is not visible.

## Concepts
- sdef
- AppleScript
- Music.app
- scripting dictionary

## Files
- `/System/Applications/Music.app`

_Importance: 3 · Confidence: 1_
