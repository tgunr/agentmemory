---
type: Search
title: Plex music videos library support research
description: Web search for adding music videos to Plex Media Server
resource: agentmemory://observation/obs_mxz1l3aa_f23b62e93c18
tags: ["Plex Media Server", "music videos", "naming convention", "global music video path", "search"]
timestamp: 2026-12-22T18:33:27.010654+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 3
confidence: 1
---
# Summary

A web search was performed to determine how to add music videos to a Plex music library. Plex Support documentation returned two supported methods (inline placement next to audio files or a separate global folder), strict naming conventions using -lyrics/-video suffixes, and the requirement to refresh the artist after adding videos.

## Facts
- Plex supports adding local artist/music videos two ways: inline alongside music files, or in a Global Music Videos Folder
- Inline artist videos use naming: Music/Artist_Name/Album_Name/Descriptive_Name-Video_Type.ext and must be in a directory containing at least one music track for the artist
- Inline track music videos use naming: Music/Artist_Name/Album_Name/Track_Filename - Descriptive_Name-Video_Type.ext and must start with the exact track filename and reside in the same directory
- Video type suffixes are -lyrics for lyrics videos and -video for regular music videos
- Global music videos folder path is set server-wide under Settings > Server > Extras > Global music video path
- A Refresh of the corresponding artist is required after adding local video files so Plex picks them up

## Concepts
- Plex Media Server
- music videos
- naming convention
- global music video path

## Files
- `https://support.plex.tv/articles/205568377-adding-local-artist-and-music-videos/`

_Importance: 3 · Confidence: 1_
