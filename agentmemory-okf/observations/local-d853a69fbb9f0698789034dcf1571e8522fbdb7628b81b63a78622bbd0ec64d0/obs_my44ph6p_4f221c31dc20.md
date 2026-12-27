---
type: CommandRun
title: Dumped Apple Music library track status to TSV
description: Chunked osascript query completed; output parsing appears misaligned
resource: agentmemory://observation/obs_my44ph6p_4f221c31dc20
tags: ["Apple Music automation", "osascript", "shell chunking", "TSV export", "parsing issue", "commandrun"]
timestamp: 2026-12-26T07:59:41.377712+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 4
confidence: 1
---
# Summary

The script successfully queried the full Apple Music library in chunks and wrote 42100 lines to status.tsv. However, the osascript output was split on commas and regrouped, causing fields to mix persistent IDs, cloud statuses, and kinds, so the resulting TSV and frequency counts are not reliable for status analysis.

## Facts
- Created and ran /tmp/hermes-music/dump_status.sh.
- Queried Music app library playlist 1 in 1000-track chunks from track 1 through 42108.
- Command completed with rc=0 and no error message.
- /tmp/hermes-music/status.tsv contains 42100 lines.
- Progress log in /tmp/hermes-music/dump.err ended at done 42001-42108.
- Sample rows contain three tab-separated hexadecimal-like values, suggesting the comma-separated osascript record output was not parsed into persistent ID, cloud status, and kind as intended.
- Second-field frequency output included 8716 AAC audio file, 8671 matched, 3325 uploaded, 2932 MPEG audio file, 1854 subscription, 1844 Apple Music AAC audio file, 315 MPEG-4 audio file, 161 purchased, 154 Purchased AAC audio file, 49 blank, 43 no longer available, 10 MPEG-4 video file, 2 unknown, 2 Internet audio stream, plus many unique IDs.

## Concepts
- Apple Music automation
- osascript
- shell chunking
- TSV export
- parsing issue

## Files
- `/tmp/hermes-music/dump_status.sh`
- `/tmp/hermes-music/status.tsv`
- `/tmp/hermes-music/dump.err`

_Importance: 4 · Confidence: 1_
