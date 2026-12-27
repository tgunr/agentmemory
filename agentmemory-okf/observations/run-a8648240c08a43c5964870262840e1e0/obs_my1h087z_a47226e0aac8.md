---
type: CommandRun
title: Searched plex-cleanup logs for A-Ha tag move entries
description: Ran grep on apply_tagmove_log.tsv and apply_delete_log.tsv in ~/plex-cleanup
resource: agentmemory://observation/obs_my1h087z_a47226e0aac8
tags: ["music library tagging", "mutagen-mp4", "case-insensitive directory normalization", "tag move log", "plex music library cleanup", "commandrun"]
timestamp: 2026-12-24T11:20:39.839507+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 5
confidence: 1
---
# Summary

A terminal command was executed to inspect the plex-cleanup tag move and delete logs for entries involving the artist A-HA/A-Ha. The tag move log reveals a directory case-normalization operation relocating music files from an uppercase "A-HA" folder to a mixed-case "A-Ha" folder, with one duplicate filename handled via a numeric suffix. No errors were reported, indicating the cleanup ran successfully for these entries.

## Facts
- Command searched both logs case-insensitively for "A-Ha|A-HA", limited to 40 lines each
- Tag move log shows mutagen-mp4 moves from /alpha/media/music/A-HA/ to /alpha/media/music/A-Ha/ (directory case normalization)
- Albums affected include "Cast In Steel" and "Hunting High And Low"
- One file "01 Take On Me.m4a" from Hunting High And Low was renamed with "(23791)" suffix due to duplicate target
- All shown tag moves have status "ok" (columns indicate success)
- Command duration was 472ms with no errors

## Concepts
- music library tagging
- mutagen-mp4
- case-insensitive directory normalization
- tag move log
- plex music library cleanup

## Files
- `~/plex-cleanup/apply_tagmove_log.tsv`
- `~/plex-cleanup/apply_delete_log.tsv`

_Importance: 5 · Confidence: 1_
