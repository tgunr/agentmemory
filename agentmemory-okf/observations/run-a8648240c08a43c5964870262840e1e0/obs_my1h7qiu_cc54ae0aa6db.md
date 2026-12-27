---
type: CommandRun
title: SSH inspection of Apple Music quarantine attributes
description: Ran on mini.local to check Media.localized directory structure and xattr tags
resource: agentmemory://observation/obs_my1h7qiu_cc54ae0aa6db
tags: ["macOS extended attributes", "com.apple.quarantine", "Apple Music library", "SSH", "xattr", "commandrun"]
timestamp: 2026-12-24T11:26:30.150847+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 4
confidence: 1
---
# Summary

An SSH command was run on mini.local to inspect the Apple Music library directory structure, quarantine extended attributes, and case-sensitivity of the Music folder. The investigation found com.apple.quarantine tags from com.apple.Music on multiple items and identified artist directories under Music/. No errors occurred during execution.

## Facts
- SSH command executed on mini.local targeting ~/Music/Music/Media.localized/Apple\ Music/
- Apple Music directory contains a "Rockin' Jukebox" folder
- xattr -l revealed com.apple.quarantine attributes attributed to com.apple.Music with two timestamp groups: 0086;00000000 and 0086;67334a31
- Music directory contains artist folders "Amos, Tori" and "Everlast", with extended attributes marked by @
- Command completed successfully: exit_code 0, is_error false, duration 850ms

## Concepts
- macOS extended attributes
- com.apple.quarantine
- Apple Music library
- SSH
- xattr

## Files
- `~/Music/Music/Media.localized/Apple\ Music/`
- `~/Music/Music/Media.localized/Music/`

_Importance: 4 · Confidence: 1_
