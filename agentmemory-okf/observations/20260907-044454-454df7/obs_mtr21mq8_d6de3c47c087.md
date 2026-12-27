---
type: Search
title: MusicKit JS add songs to playlist batch API research
description: web_search for MusicKit JS batch add songs to playlist Apple Music web
resource: agentmemory://observation/obs_mtr21mq8_d6de3c47c087
tags: ["MusicKit JS", "Apple Music API", "add tracks to library playlist", "Music User Token", "search"]
timestamp: 2026-09-07T09:45:19.946034+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 5
confidence: 1
---
# Summary

Searched for MusicKit JS batch add songs to playlist API. Found that MusicKit JS supports addToLibrary for batch library additions, and the Apple Music REST API supports adding tracks to a library playlist via POST /v1/me/library/playlists/{id}/tracks with typed track objects. Relevant for implementing playlist management in Apple Music web integration.

## Facts
- MusicKit JS provides music.api.addToLibrary({ songs: [...] }) for batch adding songs to library
- Apple Music API endpoint POST /v1/me/library/playlists/{id}/tracks adds tracks to a library playlist
- LibraryPlaylistRequestTrack type can be songs, music-videos, library-songs, or library-music-videos
- WWDC 2018 "MusicKit on the Web" covers creating and adding to playlists via MusicKit JS
- Adding to playlist requires Music User Token plus app developer token for signed-in user

## Concepts
- MusicKit JS
- Apple Music API
- add tracks to library playlist
- Music User Token

## Files
- `https://developer.apple.com/documentation/applemusicapi/add_tracks_to_library_playlist`
- `https://api.music.apple.com/v1/me/library/playlists/{id}/tracks`
- `https://stackoverflow.com/questions/51843417/musickit-js-add-video-to-playlist`

_Importance: 5 · Confidence: 1_
