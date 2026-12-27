---
type: CommandRun
title: Inspected Hermes Spotify skill directory and SKILL.md
description: Listed skill files and read first 20 lines of SKILL.md
resource: agentmemory://observation/obs_mxyyjquv_6eed66c57da1
tags: ["Hermes skill", "Spotify integration", "SKILL.md metadata", "commandrun"]
timestamp: 2026-12-22T17:08:25.399677+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 3
confidence: 1
---
# Summary

The agent listed the Spotify skill directory and read the SKILL.md header to confirm the skill's metadata, required tools, and capabilities. The Hermes Spotify skill is installed and provides playback, search, queue, playlist, device, album, and library control across Linux, macOS, and Windows.

## Facts
- Command: ls ~/.hermes/skills/media/spotify/; head -20 ~/.hermes/skills/media/spotify/SKILL.md
- Exit code: 0, duration: 137ms, no error
- Skill: spotify, version: 1.0.0, author: Hermes Agent, license: MIT
- Platforms: linux, macos, windows
- Prerequisites: 7 tools (spotify_playback, spotify_devices, spotify_queue, spotify_search, spotify_playlists, spotify_albums, spotify_library)
- Tags: spotify, music, playback, playlists, media; related skill: gif-search
- Setup guide: https://hermes-agent.nousresearch.com/docs/user-guide/features/spotify

## Concepts
- Hermes skill
- Spotify integration
- SKILL.md metadata

## Files
- `~/.hermes/skills/media/spotify/SKILL.md`

_Importance: 3 · Confidence: 1_
