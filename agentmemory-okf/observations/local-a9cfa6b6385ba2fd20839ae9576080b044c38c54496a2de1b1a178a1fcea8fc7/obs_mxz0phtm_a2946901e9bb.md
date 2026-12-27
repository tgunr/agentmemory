---
type: CommandRun
title: TSV validation found pipe character in album title
description: Validated /tmp/single_track_albums_files.tsv structure and content
resource: agentmemory://observation/obs_mxz0phtm_a2946901e9bb
tags: ["TSV parsing", "data validation", "pipe character escaping", "commandrun"]
timestamp: 2026-12-22T18:08:52.858758+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A Python script validated a TSV file of single-track album records. It confirmed 1347 well-formed rows with exactly 4 fields each, but discovered a pipe character in the album title field at row 997 ('Chartbusters CD Music Library | CGC-502'), which may require escaping or special handling downstream.

## Facts
- File /tmp/single_track_albums_files.tsv contains 1347 tab-separated rows
- All rows have exactly 4 fields; no malformed rows found
- Row 997 (1-based) / index 996: ['Three Dog Night', 'Chartbusters CD Music Library | CGC-502', 'Bing Bang Boom', '/alpha/media/music/Highway 101/Chartbusters CD Music Library _ CGC-502/15. Bing Bang Boom.m4a']
- Pipe character '|' found in title field at row 997: 'Chartbusters CD Music Library | CGC-502'
- Code execution completed successfully in 6450ms with exit code 0

## Concepts
- TSV parsing
- data validation
- pipe character escaping

## Files
- `/tmp/single_track_albums_files.tsv`

_Importance: 4 · Confidence: 1_
