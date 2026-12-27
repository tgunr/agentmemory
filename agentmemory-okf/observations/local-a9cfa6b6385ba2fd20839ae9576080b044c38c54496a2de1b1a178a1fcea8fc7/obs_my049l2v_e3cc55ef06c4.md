---
type: CommandRun
title: Plex music artist mismatch analysis across library folders
description: Ran Python script in /home/davec/plex-cleanup comparing Plex artist vs tag_artist/tag_albumartist
resource: agentmemory://observation/obs_my049l2v_e3cc55ef06c4
tags: ["Plex music library metadata", "artist name normalization", "ID3 tag vs Plex artist mismatch", "JSONL log processing", "commandrun"]
timestamp: 2026-12-23T12:36:15.223640+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A diagnostic Python script was executed to scan a Plex music library export (all_tracks_with_tags.jsonl) and identify folders where the Plex artist field disagrees with the ID3/metadata tag_artist or tag_albumartist fields. The script normalizes artist names (unicode, case, punctuation, "Last, First" inversion) and reports mismatch counts per top-level folder. Results show systematic artist name discrepancies in folders like Singles, Prince, Sting, and P!nk, suggesting a need for tag cleanup or Plex library matching fixes.

## Facts
- Command: python3 script reading all_tracks_with_tags.jsonl, grouping tracks by top-level folder under /music/
- Normalization: strips non-alphanumeric, lowercases, NFKD unicode; handles "Last, First" name swap; ignores playlist/VA/soundtrack/unknown placeholder artists
- Mismatch defined when norm(plex_artist) doesn't match norm(tag_artist) or swapped variants
- Key findings: Singles folder 1039 tracks/1036 mismatches (Plex: Three Dog Night vs tags: Santana, Conway Twitty); Prince folder 154/154 (Plex: "O" vs tags: Prince); Sting & The Police folder 108/108 (Plex: Sting & The Police vs tags: Sting); Michael, George 53/53 (Plex: "Michael, George (& Queen)" vs tags: "Michael, George"); P!nk 44/44 (Plex: Pink vs tags: P!nk); EMF 46/46
- Compilations folder: 990 tracks, 484 mismatches, 332 missing tag artists; Soundtrack folder: 352 tracks, 131 mismatches, 190 missing tag artists
- Output truncated after Trío Los Panchos entry; summary count of folders with mismatch/noart was printed

## Concepts
- Plex music library metadata
- artist name normalization
- ID3 tag vs Plex artist mismatch
- JSONL log processing

## Files
- `/home/davec/plex-cleanup/all_tracks_with_tags.jsonl`

_Importance: 5 · Confidence: 1_
