---
type: CommandRun
title: Search macOS Notes for rent-related notes
description: osascript query filtered by grep
resource: agentmemory://observation/obs_mu5ral42_004aa03bfb48
tags: ["osascript", "AppleScript", "macOS Notes", "grep", "commandrun"]
timestamp: 2026-09-17T16:40:54.624353+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 2
confidence: 1
---
# Summary

A terminal command queried the macOS Notes application via AppleScript to list all note names, then filtered for notes containing "rent". The search returned one match titled "Rents Due & Paid — James West (Eviction)" with a successful exit code. This indicates the user located a note related to rental payments or eviction records.

## Facts
- Command used osascript to tell application "Notes" to get name of every note in folder "Notes"
- Output was piped through tr to split on commas, then grep -i "rent" for case-insensitive match
- Found one matching note: "Rents Due & Paid — James West (Eviction)"
- Exit code was 0 with no error output

## Concepts
- osascript
- AppleScript
- macOS Notes
- grep

_Importance: 2 · Confidence: 1_
