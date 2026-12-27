---
type: file_edit
title: Prefix album tracks API call with BASE URL
description: fetchAllTracks in index.html
resource: agentmemory://observation/obs_mtr50mll_ccdea86c4ef9
tags: ["BASE URL prefix", "API path resolution", "relative vs absolute fetch URLs", "file_edit"]
timestamp: 2026-09-07T11:08:31.969305+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 5
confidence: 1
---
# Summary

A relative API path in fetchAllTracks was updated to prepend the BASE constant, ensuring album track requests resolve against the configured base URL rather than the page origin. This keeps batched track fetches consistent with other API calls that already use BASE.

## Facts
- File modified: /private/tmp/apple-all-deploy/index.html
- Line ~278: changed apiCall(`/api/album/tracks?id=${al.id}`) to apiCall(BASE + `/api/album/tracks?id=${al.id}`)
- Context: inside fetchAllTracks loop, batching album track fetches with CHUNK size

## Concepts
- BASE URL prefix
- API path resolution
- relative vs absolute fetch URLs

## Files
- `/private/tmp/apple-all-deploy/index.html`

_Importance: 5 · Confidence: 1_
