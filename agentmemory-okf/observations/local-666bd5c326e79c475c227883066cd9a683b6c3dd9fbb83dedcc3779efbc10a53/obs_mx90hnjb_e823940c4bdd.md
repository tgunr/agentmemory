---
type: Search
title: Apple Music API add tracks to library playlist documentation lookup
description: web_search for track limit per request in Apple Music API
resource: agentmemory://observation/obs_mx90hnjb_e823940c4bdd
tags: ["Apple Music API", "library playlist", "REST API", "music user token", "search"]
timestamp: 2026-12-04T13:20:46.439968+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 3
confidence: 1
---
# Summary

Searched Apple Music API documentation for the maximum number of tracks per request when adding tracks to a library playlist. Found the official Apple Developer Documentation endpoint reference and the am-api Rust crate implementation. The endpoint accepts track identifier/type pairs in the request body and returns 204 on success, but the visible results did not explicitly state the 100-track limit queried.

## Facts
- Endpoint: POST https://api.music.apple.com/v1/me/library/playlists/{id}/tracks
- Success response code: 204 No Content
- Requires a music user token via Authorization header
- Supported resource types: MusicVideo, Song, LibraryMusicVideo, LibrarySong
- Optional query parameter `l` for localization language tag
- Rust crate am-api 1.1.0 implements add_tracks with validation of supported resource types

## Concepts
- Apple Music API
- library playlist
- REST API
- music user token

## Files
- `https://developer.apple.com/documentation/applemusicapi/add-tracks-to-a-library-playlist`
- `https://docs.rs/crate/am-api/latest/source/src/resource/library/playlist.rs`

_Importance: 3 · Confidence: 1_
