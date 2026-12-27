---
type: CommandRun
title: Album track duplicate detection via normalized song matching
description: Python analysis of single vs multi-track album song overlap by same artist
resource: agentmemory://observation/obs_mxz140g0_33ee160f9a4b
tags: ["data deduplication", "string normalization NFKD", "album track analysis", "commandrun"]
timestamp: 2026-12-22T18:20:10.176326+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A Python script analyzed album track rows to find duplicate songs across albums by the same artist. It normalized song titles (NFKD, lowercase, alphanumeric-only), grouped tracks by album, indexed multi-track albums by (artist_id, normalized song), and checked single albums against that index. The result identifies 207 duplicate single-album songs, 1140 unique remaining, and 4 blank songs.

## Facts
- 207 single-album songs already exist in another multi-track album by the same artist
- 1140 single-album songs remain after excluding duplicates
- 4 blank song single albums and 4 blank song rows in general
- Normalization: NFKD unicode, lowercase, regex strip non-alphanumeric except spaces
- Tracks grouped by album_id; singles separated from multi-track albums

## Concepts
- data deduplication
- string normalization NFKD
- album track analysis

_Importance: 4 · Confidence: 1_
