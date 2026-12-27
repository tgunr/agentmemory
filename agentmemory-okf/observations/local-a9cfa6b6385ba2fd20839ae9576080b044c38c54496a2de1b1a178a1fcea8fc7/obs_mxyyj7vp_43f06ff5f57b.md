---
type: FileRead
title: Read hermes-plex-music plugin catalog and media-tools skill docs
description: Terminal command head -50 on plugin YAML and head -40 on SKILL.md
resource: agentmemory://observation/obs_mxyyj7vp_43f06ff5f57b
tags: ["hermes plugin catalog", "hermes-plex-music", "Plex Media Server integration", "media-tools skill", "Hermes desktop plugin", "fileread"]
timestamp: 2026-12-22T17:08:00.805879+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 3
confidence: 1
---
# Summary

Read the hermes-plex-music plugin catalog YAML and the media-tools SKILL.md documentation to inventory available Hermes desktop plugins and media skills. The Plex music plugin is a community-tier desktop plugin requiring Hermes >=0.21 on Windows, while media-tools covers GIF search, music generation, Manim animations, p5.js generative art, and AI images.

## Facts
- Plugin: hermes-plex-music, repo: https://github.com/imzacksong/hermes-plex-music, sha: c583d6fdaac61d2108bada99b275460b4d08a993
- Maintainer: imzacksong, tier: community, category: desktop, requires_hermes: '>=0.21', platforms: [windows]
- Plugin provides no tools, hooks, or middleware; requires no env vars
- Description: Mini-Plexamp statusbar player for Plex music library; likes synced to Liked Songs, custom playlists, shuffle/repeat, sleep timer, queue editing, OS media keys
- media-tools skill version 1.0.0, author: Hermes Agent, license: MIT, tags: media, GIF, music, animation, p5js, YouTube, ASCII, audio
- media-tools sections: AI Product & Mockup Images, GIF Search (Tenor via curl+jq), Music Generation (HeartMuLa, AudioCraft/MusicGen), Manim animations, p5.js generative art, Songsee audio spectrograms
- Files read: /home/davec/.hermes/hermes-agent/plugin-catalog/hermes-plex-music.yaml and ~/.hermes/skills/media/media-tools/SKILL.md

## Concepts
- hermes plugin catalog
- hermes-plex-music
- Plex Media Server integration
- media-tools skill
- Hermes desktop plugin

## Files
- `/home/davec/.hermes/hermes-agent/plugin-catalog/hermes-plex-music.yaml`
- `~/.hermes/skills/media/media-tools/SKILL.md`

_Importance: 3 · Confidence: 1_
