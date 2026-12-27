---
type: CommandRun
title: List available macOS rounded fonts
description: Search for kid-friendly/chalk/marker style fonts installed on the system
resource: agentmemory://observation/obs_mxi2p3mo_902beab4a210
tags: ["macOS fonts", "SF Rounded", "font availability", "commandrun"]
timestamp: 2026-12-10T21:32:28.704680+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 2
confidence: 1
---
# Summary

A terminal command searched installed macOS font directories for kid-friendly fonts (rounded, chalk, comic, marker, handwriting styles). Only Apple's SF-Compact-Rounded and SF-Pro-Rounded families matched, indicating no chalkboard/marker-style fonts are installed system-wide.

## Facts
- Command searched /System/Library/Fonts, /Library/Fonts, and ~/Library/Fonts for fonts matching round/chalk/comic/marker/hand/etc.
- Found SF-Compact-Rounded family (Black, Bold, Heavy, Light, Medium, Regular, Semibold, Thin, Ultralight)
- Found SF-Pro-Rounded family (Black, and likely others)
- No chalk, comic, marker, or handwriting fonts found among installed system fonts

## Concepts
- macOS fonts
- SF Rounded
- font availability

_Importance: 2 · Confidence: 1_
