---
type: file_write
title: Apple Music API research notes for Music Vault add-all tool
description: Verified reference on MusicKit auth, playlist bulk-add limits, and a misleading 500 error
resource: agentmemory://observation/obs_mx90oqe2_98fc2751d7be
tags: ["Apple Music API", "MusicKit", "ES256 JWT", "Music User Token", "playlist bulk-add", "bisection debugging", "204 No Content", "file_write"]
timestamp: 2026-12-04T13:26:16.730291+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 6
confidence: 1
---
# Summary

A write_file captured verified notes for repairing the Music Vault "add all" tool, documenting two-token Apple Music auth and playlist bulk-add constraints. The key insight is that a 500 on add-tracks is usually Apple rejecting the write, often due to a non-editable playlist or one poison item, so recursive bisection isolates failing songs without losing the whole batch. These details matter for implementing reliable playlist updates and correct error handling.

## Facts
- Apple Music API uses two required tokens for library writes: an ES256 developer JWT sent as Authorization: Bearer, and a Music User Token sent as Music-User-Token forwarded from the client to the server.
- Developer JWT header uses alg ES256 and kid KeyID; payload has iss TeamID, iat, exp, max 6 months with 30 days a safe default, signed with the .p8 private key. Node signing uses crypto.sign('sha256', input, {key, dsaEncoding: 'ieee-p1363'}) to get raw r||s instead of DER; cache it rather than resigning per request.
- Catalog endpoints need only the developer token; anything under /v1/me/ also needs the user token.
- Endpoints used: GET /v1/catalog/{sf}/search?term=..&types=artists, GET /v1/catalog/{sf}/artists/{id}?views=top-songs, GET /v1/catalog/{sf}/artists/{id}/albums, GET /v1/catalog/{sf}/albums/{id}/tracks, GET /v1/me/library/playlists, GET /v1/me/library/playlists/{id}?include=tracks, POST /v1/me/library/playlists, POST /v1/me/library/playlists/{id}/tracks.
- Relationships such as tracks and albums are capped at 100 per request and must be followed via next. Adds use payload data:[{id: catalog song id, type:'songs'}].
- POST /v1/me/library/playlists/{id}/tracks returning 500 with errors[0].code 50001, title Upstream Service Error, detail Unable to update tracks, is Apple rejecting the write rather than an outage.
- Likely causes in order: playlist not editable (attributes.canEdit false for collaborative, Apple-curated, or Music.app-created playlists, so return a clear 409 before writing), one bad song poisoning the whole batch (region-restricted, unavailable in storefront, or already in library), or batch too large; send at most 100 per request.
- code 50000 Internal Service Error is the sibling error shape from playlist creation.
- Poison-item isolation is done by halving the batch and retrying recursively; a single id that still fails is the culprit and the rest are added, with recursion depth bounded, a brief pause between halves, and rejected ids reported to the user.
- Add-tracks returns 204 No Content with no body, so the number added equals sent count minus bisected-out failures.
- Dedupe by id before adding because Apple accepts duplicates and re-runs otherwise create repeats.

## Concepts
- Apple Music API
- MusicKit
- ES256 JWT
- Music User Token
- playlist bulk-add
- bisection debugging
- 204 No Content

_Importance: 6 · Confidence: 1_
