---
type: file_write
title: Write diagnostic script to inspect Plex track tags for Three Dog Night
description: Post-tool-call output from write_file hook
resource: agentmemory://observation/obs_mxz2od1n_ddd0467122d3
tags: ["mutagen audio tag inspection", "Plex metadata provenance", "TSV track export analysis", "file_write"]
timestamp: 2026-12-22T19:03:59.243455+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 3
confidence: 1
---
# Summary

A diagnostic Python script was created to determine where the artist name "Three Dog Night" originates in Plex track metadata by examining raw audio tags via mutagen. The script filters a Plex track TSV export for the artist, scans tag fields for the name, and samples files with empty artist fields to trace tag provenance.

## Facts
- Wrote Python script /home/davec/.hermes/cache/scratch/tdn_tags_detail.py (1796 bytes), verified OK
- Script reads /tmp/plex_all_tracks.tsv (fields: tid, pid, ptitle, aid, atitle, ttitle, path) and filters rows where atitle == 'Three Dog Night' (Plex artist 1601)
- Uses mutagen to read audio file tags and checks for 'Three Dog Night' presence across non-artwork tag fields
- Reports track count, files containing TDN in tags, no-tag count, and empty-artist file count; prints sample empty-artist tag dumps excluding APIC/covr

## Concepts
- mutagen audio tag inspection
- Plex metadata provenance
- TSV track export analysis

## Files
- `/home/davec/.hermes/cache/scratch/tdn_tags_detail.py`

_Importance: 3 · Confidence: 1_
