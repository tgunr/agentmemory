---
type: FileRead
title: Music Vault index.html contains Apple Music Add-All web app
description: Read first 80 lines of index.html showing HTML structure, CSS, and start of JS
resource: agentmemory://observation/obs_mtr49vfn_e06d92c4ad22
tags: ["MusicKit JS", "Apple Music API", "single-page application", "fileread"]
timestamp: 2026-09-07T10:47:43.710581+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 5
confidence: 1
---
# Summary

The agent read the first 80 lines of index.html for the Music Vault Apple Music Add-All web application. The file contains a dark-themed single-page app using MusicKit JS to search artists and bulk-add tracks to playlists. Only the HTML/CSS and the beginning of the JavaScript block were visible due to output truncation.

## Facts
- File path: /Users/davec/apple-music-add-all/index.html
- Loads MusicKit JS from https://js-cdn.music.apple.com/musickit/v3/musickit.js
- Dark theme CSS custom properties: --accent #fa2d48, --bg #121212, --card #1e1e1e, --text #f5f5f7
- App searches an artist, then adds Top Songs or Singles & EPs to a playlist in one click
- Auth bar includes Sign in with Apple Music button and authorization status span
- JavaScript block begins at line 68 with music, currentArtist, currentTracks, and storefront='us' variables

## Concepts
- MusicKit JS
- Apple Music API
- single-page application

## Files
- `/Users/davec/apple-music-add-all/index.html`

_Importance: 5 · Confidence: 1_
