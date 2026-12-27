---
type: Search
title: Search index.php for cache/thumb/src/designs/path references
description: Inlay investigation cache viewer template
resource: agentmemory://observation/obs_mx9an2hh_33e88dfebae4
tags: ["render cache", "thumbnail rendering", "URL encoding path segments", "preview fallback", "search"]
timestamp: 2026-12-04T18:04:55.253767+00:00
source: agentmemory
session_id: 20261204_113509_4beb45
importance: 4
confidence: 1
---
# Summary

Searched the inlay investigation index.php to trace how cached designs and thumbnails are loaded and rendered. The page consumes a manifest.json from /beta/design/PanelWebcache and renders thumbs through a urlenc helper, with client-side preview rendering that degrades to original thumbnails on failure.

## Facts
- File searched: /Users/davec/.hermes/cache/scratch/inlay_investigation/index.php
- 31 matches returned for pattern "cache|thumb|src|designs|base|path"
- Reads live render cache from /beta/design/PanelWebcache/manifest.json (no design files)
- urlenc() URL-encodes each path segment, keeps slashes, handles spaces/unicode
- Thumbs rendered via img src using urlenc($c['thumb']) / urlenc($d['thumb'])
- Preview modes: original, gold, inlay; falls back to original thumb on error
- Modal sync reads card dataset.thumb and img src for lightbox display

## Concepts
- render cache
- thumbnail rendering
- URL encoding path segments
- preview fallback

## Files
- `/Users/davec/.hermes/cache/scratch/inlay_investigation/index.php`

_Importance: 4 · Confidence: 1_
