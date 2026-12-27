---
type: FileRead
title: Read Music Vault index.html (Apple Music Add-All app)
description: Tool: read_file on /tmp/apple-all-deploy/index.html
resource: agentmemory://observation/obs_mtr5pouz_4d573f47c3d7
tags: ["Apple Music integration", "MusicKit JS", "single-page application", "playlist management", "fileread"]
timestamp: 2026-09-07T11:28:01.277831+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 5
confidence: 1
---
# Summary

Read the index.html for Music Vault, a self-contained Apple Music web app that lets users search an artist and bulk-add top songs or singles/EPs to a playlist in one click. The file contains embedded CSS and partial HTML/JS, relies on Apple's MusicKit JS CDN script, and uses a dark themed interface with an auth bar and song selection UI. Output was truncated, so the complete application logic could not be captured.

## Facts
- Read /tmp/apple-all-deploy/index.html, a single-file HTML app titled "Music Vault — Apple Music Add-All"
- Loads MusicKit JS v3 from https://js-cdn.music.apple.com/musickit/v3/musickit.js (async)
- Dark theme using CSS variables: accent #fa2d48, bg #121212, card #1e1e1e, text #f5f5f7
- UI features: artist search input, Top Songs / Singles & EPs tabs, per-song checkboxes, select-all, playlist add toolbar, auth bar with "Sign in with Apple Music" button
- Content was truncated after the auth bar section; full JavaScript logic not visible

## Concepts
- Apple Music integration
- MusicKit JS
- single-page application
- playlist management

## Files
- `/tmp/apple-all-deploy/index.html`

_Importance: 5 · Confidence: 1_
