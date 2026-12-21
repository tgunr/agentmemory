---
type: discovery
title: List media skills via skills_list
description: skills_list called with category=media
resource: agentmemory://observation/obs_mtncg1dc_ec5c2d480a5e
tags: ["skills_list", "media skills discovery", "media-tools", "spotify", "discovery"]
timestamp: 2026-09-04T19:25:23.504621+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 2
confidence: 1
---
# Summary

The agent called skills_list with category "media" to discover available media-related skills. Two skills were returned: media-tools, a broad media generation and processing capability covering GIFs, music, animations, generative art, audio viz, YouTube transcripts, and ASCII art/video, and spotify for playback, search, queue, playlist, and device management. This establishes the available media capabilities for subsequent use.

## Facts
- Tool skills_list invoked with input {"category": "media"}
- Result: success=true, count=2, categories=["media"]
- Skill "media-tools": Generate and process media: GIF search, music generation (Suno/HeartMuLa), animations (Manim), generative art (p5.js), audio viz, YouTube transcripts, ASCII art/video
- Skill "spotify": Spotify: play, search, queue, manage playlists and devices
- Hint: Use skill_view(name) to see full content, tags, and linked files

## Concepts
- skills_list
- media skills discovery
- media-tools
- spotify

_Importance: 2 · Confidence: 1_
