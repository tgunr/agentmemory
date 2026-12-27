---
type: CommandRun
title: Locate "Train Of Thought" entry in Plex tagmove log
description: grep of ~/plex-cleanup/apply_tagmove_log.tsv for A-HA/Hunting High And Low track 02
resource: agentmemory://observation/obs_my1i4txs_afaabbc15a0b
tags: ["Plex media library cleanup", "tagmove log (TSV) audit", "mutagen-mp4 metadata tagging", "case-sensitive path / duplicate file detection", "commandrun"]
timestamp: 2026-12-24T11:52:14.224648+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 2
confidence: 1
---
# Summary

A diagnostic grep confirmed that the "Train Of Thought" (A-HA - Hunting High And Low, track 02) move was logged once as successful using mutagen-mp4. The only difference between source and destination is the artist folder capitalization (A-HA vs A-Ha), which is relevant for resolving case-collision or duplicate-file questions in the Plex cleanup.

## Facts
- Command grepped ~/plex-cleanup/apply_tagmove_log.tsv for "Train Of Thought" filtered to rows where column 3 is "A-HA/Hunting High And Low" or column 4 matches "Hunting High And Low - 02", plus counted total matches and showed the "A-HA - Hunting High And Low - 02" lines.
- Exactly one matching log entry exists at line 16666: log id 23803, status ok, tool mutagen-mp4.
- Source path /alpha/media/music/A-HA/Hunting High And Low/A-HA - Hunting High And Low - 02 - Train Of Thought.m4a; destination path /alpha/media/music/A-Ha/Hunting High And Low/A-HA - Hunting High And Low - 02 - Train Of Thought.m4a (artist folder differs only by case: A-HA vs A-Ha).
- Trailing fields on that row are 1, 1, 1 (likely move/count/checksum-related counters).
- grep -c "Train Of Thought" returned 1, so this is the only occurrence of that track in the entire log.

## Concepts
- Plex media library cleanup
- tagmove log (TSV) audit
- mutagen-mp4 metadata tagging
- case-sensitive path / duplicate file detection

## Files
- `~/plex-cleanup/apply_tagmove_log.tsv`

_Importance: 2 · Confidence: 1_
