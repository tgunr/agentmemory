---
type: CommandRun
title: Check YouTube oembed availability for 11 video IDs
description: All 11 IDs returned HTTP 200
resource: agentmemory://observation/obs_mxz17j05_bdd36181bd3e
tags: ["YouTube oembed", "video availability validation", "commandrun"]
timestamp: 2026-12-22T18:22:54.197705+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 4
confidence: 1
---
# Summary

A terminal loop queried YouTube's oembed endpoint for 11 video IDs to confirm embed availability. Every ID returned HTTP 200, indicating all videos exist and are embeddable.

## Facts
- Command looped over 11 YouTube video IDs and queried the oembed endpoint for each
- All returned HTTP 200: ieXn7Tb7IoA, UePCDkouNf8, k2ANB6oh09Y, PEy6968xO-I, TjmOGtTBU78, qRO7Kh2SD30, 9nraC4mRlzY, qQveXNnbkN8, utFb4VbTMvY, --LeQjpyHp8, AywQegBaKho
- No errors; exit code 0; duration ~1063 ms

## Concepts
- YouTube oembed
- video availability validation

_Importance: 4 · Confidence: 1_
