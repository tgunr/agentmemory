---
type: FileRead
title: Apple Music API reference: JWT recipe and endpoint catalog
description: Developer token generation and verified endpoints for catalog and user library
resource: agentmemory://observation/obs_mtr5by0e_be36c16c31ba
tags: ["Apple Music API", "JWT ES256", "MusicKit", "Music-User-Token", "OAuth-style auth", "fileread"]
timestamp: 2026-09-07T11:17:19.975982+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 6
confidence: 1
---
# Summary

Read the Apple Music skill reference documenting how to mint the ES256 developer JWT (including the required ieee-p1363 signature encoding) and the two-header auth model. It catalogs verified catalog and user-library endpoints plus common error interpretations, serving as the implementation guide for Apple Music integration.

## Facts
- Developer JWT uses ES256: header {alg:'ES256', kid:KEY_ID}, payload {iss:TEAM_ID, iat, exp:+30 days}, signed with .p8 private key
- Node crypto.sign must use dsaEncoding:'ieee-p1363' (raw r||s); Node default DER is rejected by Apple
- Two auth headers: catalog reads use Bearer dev JWT only; user-library writes additionally require Music-User-Token (MUT) from browser authorize()
- Catalog endpoints: search, artist top-songs via ?views=top-songs, albums/singles with pagination, album tracks
- /artists/{id}/top-songs is NOT a route; top songs only available as views=top-songs query param on artist resource
- User library endpoints: list playlists, create playlist, batch add tracks via POST .../playlists/{id}/tracks with {data:[{id,type:'songs'}]}
- Storefront 'us' works for US accounts; MusicKit exposes storefrontId
- Error codes: 401/403 = missing/expired MUT; 404 = wrong path shape or bad id; errors[].detail carries real message

## Concepts
- Apple Music API
- JWT ES256
- MusicKit
- Music-User-Token
- OAuth-style auth

## Files
- `/Users/davec/.hermes/skills/media/apple-music/references/apple-music-api.md`

_Importance: 6 · Confidence: 1_
