---
type: FileRead
title: Apple Music API reference loaded (api-access skill)
description: references/apple-music.md
resource: agentmemory://observation/obs_mx9h97ju_792ac59d2ffa
tags: ["Apple Music API", "MusicKit", "ES256 JWT", "Music User Token", "batch poisoning", "playlist editability", "fileread"]
timestamp: 2026-12-04T21:10:05.946406+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 5
confidence: 1
---
# Summary

Loaded the Apple Music API reference documenting two-token auth, 100-item relationship cap, and a misleading 500 error on track adds. The 500 usually means playlist not editable (check canEdit) or a poison item; mitigation is halving batch recursively and reporting rejected ids.

## Facts
- Two-layer auth: developer token (ES256 JWT, Bearer) + Music User Token (Music-User-Token header); catalog endpoints need only dev token, /v1/me/ needs both
- JWT signed with crypto.sign('sha256', ..., {dsaEncoding:'ieee-p1363'}) for raw r||s; max 6 months, 30 days safe default
- Relationships (tracks/albums) capped at 100 per request; follow next for paging
- POST /v1/me/library/playlists/{id}/tracks rejects writes with misleading 500 code 50001 "Unable to update tracks"
- Primary cause: playlist not editable (check attributes.canEdit); collaborative/curated/Music.app playlists return canEdit:false
- Other causes: one poison item in batch, or batch over 100
- Isolate poison by halving batch recursively; single failing id is culprit; report rejected ids
- code 50000 "Internal Service Error" is sibling from playlist creation

## Concepts
- Apple Music API
- MusicKit
- ES256 JWT
- Music User Token
- batch poisoning
- playlist editability

## Files
- `references/apple-music.md`

_Importance: 5 · Confidence: 1_
