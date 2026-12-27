---
type: CommandRun
title: Python tag export script timed out after ~34.6k of 41.08k tracks
description: python3 /home/davec/.hermes/cache/scratch/all_tracks_tags_jsonl.py
resource: agentmemory://observation/obs_mxz2yo2l_e890afc20e1c
tags: ["batch processing", "timeout", "Python script", "JSONL export", "commandrun"]
timestamp: 2026-12-22T19:12:00.093414+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

The all_tracks_tags_jsonl.py export job was terminated by the 60-second timeout after processing roughly 34,600 of 41,080 tracks. It must be rerun with a longer timeout or made resumable to avoid losing the partial progress.

## Facts
- Command: python3 /home/davec/.hermes/cache/scratch/all_tracks_tags_jsonl.py with a 60s timeout
- Script processes 41080 items and prints progress every 200 items
- Run reached approximately 34600 / 41080 before being killed
- Exit code 124 (timeout); duration 60906 ms exceeded the 60s limit
- is_error: true; no completion/summary output was produced

## Concepts
- batch processing
- timeout
- Python script
- JSONL export

## Files
- `/home/davec/.hermes/cache/scratch/all_tracks_tags_jsonl.py`

_Importance: 5 · Confidence: 1_
