---
type: CommandRun
title: Inspect Pink/P!nk music metadata with mutagen
description: Python script reading M4A tags from /alpha/media/music
resource: agentmemory://observation/obs_my0479mc_8ac7ce7558fb
tags: ["music metadata", "mutagen", "M4A tags", "artist directory inconsistency", "commandrun"]
timestamp: 2026-12-23T12:34:27.060169+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A Python one-liner using mutagen scanned the first six Pink and four P!nk M4A files to compare artist, album artist, album, and title tags. It revealed inconsistent artist directory naming (Pink vs P!nk) and that the older Can't Take Me Home album has no album artist tag while Beautiful Trauma does. The command was auto-approved under a pre-existing 'always' approval despite being flagged for heredoc execution.

## Facts
- Script used mutagen to read M4A tags from /alpha/media/music/Pink/*/* and /alpha/media/music/P!nk/*/*
- Pink/Can't Take Me Home tracks show ART=['Pink'], AART empty, ALB=['Can't Take Me Home']
- P!nk/Beautiful Trauma tracks show ART=['P!nk'], AART=['P!nk'], ALB=['Beautiful Trauma']
- Artist directories use inconsistent spelling: Pink vs P!nk
- Older album lacks album artist tag while newer album has it set
- Command flagged for heredoc script execution and auto-approved via saved 'always' approval; exit_code 0

## Concepts
- music metadata
- mutagen
- M4A tags
- artist directory inconsistency

## Files
- `/alpha/media/music/Pink/*/*`
- `/alpha/media/music/P!nk/*/*`

_Importance: 4 · Confidence: 1_
