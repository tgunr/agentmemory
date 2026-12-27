---
type: CommandRun
title: Fetched and parsed Plex Support article on local music videos
description: curl downloaded support.plex.tv article; Python stripped HTML and printed text
resource: agentmemory://observation/obs_mxz1nty9_a939a0ca176e
tags: ["web scraping", "HTML parsing", "Plex media organization", "Plex スキャナーとメタデータエージェント", "commandrun"]
timestamp: 2026-12-22T18:35:34.881643+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 4
confidence: 1
---
# Summary

A terminal command fetched a Plex Support webpage about organizing local artist and music videos, saved the raw HTML to /tmp/plex_mv.html, then used Python regex and html.unescape to convert it to readable text. The extracted content confirms Plex recommends separating media types into distinct directories for best scanner and metadata agent matching.

## Facts
- Tool: terminal, duration 1672ms, status ok, no error
- Command: curl -sL -A 'Mozilla/5.0' https://support.plex.tv/articles/205568377-adding-local-artist-and-music-videos/ -o /tmp/plex_mv.html
- Downloaded file size: 109290 bytes at /tmp/plex_mv.html
- Python script removed script/style tags, converted br and block elements to newlines, stripped remaining HTML, unescaped entities, and collapsed blank lines
- Article topic: Adding Local Artist and Music Videos; advises separating Movies, Music, and TV Shows into separate main directories under /Media
- Tool call ID: call_03338382f308a1a9e2798a89; task ID: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5

## Concepts
- web scraping
- HTML parsing
- Plex media organization
- Plex スキャナーとメタデータエージェント

## Files
- `/tmp/plex_mv.html`
- `https://support.plex.tv/articles/205568377-adding-local-artist-and-music-videos/`

_Importance: 4 · Confidence: 1_
