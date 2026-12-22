---
type: file_write
title: Apple Music API reference documentation written
description: skill_manage write_file operation for references/apple-music-api.md
resource: agentmemory://observation/obs_mtr3tosd_63dd6b6784ff
tags: ["Apple Music API", "ES256 JWT", "Music-User-Token", "ieee-p1363 encoding", "file_write"]
timestamp: 2026-09-07T10:35:08.591689+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 4
confidence: 1
---
# Summary

The skill_manage tool wrote Apple Music API reference documentation covering ES256 developer JWT generation, dual authentication headers, verified catalog and user-library endpoints, and error code handling. The document emphasizes the ieee-p1363 encoding requirement for Node crypto signatures and clarifies that top songs use a query parameter rather than a nested route. This serves as an integration reference for Apple Music catalog and library operations.

## Facts
- ES256 developer JWT uses kid header from AuthKey filename and iss payload with 10-char TEAM_ID
- Node crypto.sign requires dsaEncoding: 'ieee-p1363' for raw r||s signature instead of default DER
- Catalog reads use Authorization: Bearer <dev JWT>; user-library writes also require Music-User-Token header
- Top songs accessed via views=top-songs query param on artist resource, not a nested /top-songs route
- Batch add playlist tracks via POST /v1/me/library/playlists/{id}/tracks with body {data:[{id,type:'songs'}]}
- 401/403 errors indicate missing or expired Music-User-Token; 404 indicates wrong path shape or bad id

## Concepts
- Apple Music API
- ES256 JWT
- Music-User-Token
- ieee-p1363 encoding

## Files
- `references/apple-music-api.md`

_Importance: 4 · Confidence: 1_
