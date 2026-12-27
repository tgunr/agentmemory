---
type: Search
title: Apple Music API LibrarySongs.Attributes and playParams research
description: Web search for LibrarySongs.Attributes playParams catalogId songId
resource: agentmemory://observation/obs_mx9h1r3g_784d28da73e1
tags: ["Apple Music API", "LibrarySongs.Attributes", "playParams.catalogId", "library vs catalog id spaces", "search"]
timestamp: 2026-12-04T21:04:18.028978+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 5
confidence: 1
---
# Summary

Searched Apple Music API docs to confirm how LibrarySongs.Attributes exposes playable identifiers. Confirmed that playParams.catalogId is the correct id for playback, while the library song id itself is not playable. Also confirmed dateAdded is unavailable per song, making a "Recently Added" song sort impossible.

## Facts
- LibrarySongs.Attributes.playParams includes id, kind, isLibrary, reporting, catalogId, reportingId fields
- A library song's own id is not playable; playParams.catalogId is the playable catalog id
- Apple has two non-interchangeable id spaces: library ids (l./r.) vs catalog ids
- dateAdded is not available per song in LibrarySongs.Attributes; extend=dateAdded does not work (0 of 541 measured)
- GET /v1/me/library/recently-added returns a mixed ResourceCollectionResponse of albums and playlists, not individual songs

## Concepts
- Apple Music API
- LibrarySongs.Attributes
- playParams.catalogId
- library vs catalog id spaces

_Importance: 5 · Confidence: 1_
