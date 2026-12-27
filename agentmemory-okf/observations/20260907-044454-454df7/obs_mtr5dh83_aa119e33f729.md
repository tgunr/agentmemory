---
type: file_edit
title: Patched apple-music skill: deployment, rate limiting, dedupe, API docs
description: 5 skill_manage operations applied successfully
resource: agentmemory://observation/obs_mtr5dh83_aa119e33f729
tags: ["Apple Music API", "subpath deployment", "Apache reverse proxy", "rate limiting retry", "deduplication", "systemd user unit", "file_edit"]
timestamp: 2026-09-07T11:18:31.500791+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 6
confidence: 1
---
# Summary

The apple-music skill was patched across SKILL.md and two reference files. Changes document production deployment behind an Apache subpath, rate-limit handling for bulk Apple API calls, multi-layer deduplication for idempotent batch adds, per-row selection for large discographies, and playlist-track fetching for dedupe pre-checks. All 5 operations succeeded.

## Facts
- Updated server description: localhost in dev, behind HTTPS reverse proxy in prod
- Added deployment section: subpath behind existing HTTPS Apache vhost, ProxyPass pair with matching paths, APP_BASE stripping, BASE prefix on frontend fetches, systemd user unit + loginctl enable-linger
- Created references/deployment-subpath-apache.md with full recipe
- Added rate limiting guidance: server-side retry wrapper (exponential backoff + jitter, honor Retry-After, ~5 attempts) for catalog reads and library writes; client-side chunked album fetches (~5/batch, ~350ms gap) with progress indicator
- Added dedupe layers: client Set on exact ID, signature key name+artist+duration±3s, server skips IDs already in destination playlist for idempotent re-runs
- Added large discography selection: checkbox per row + Select All toggle, add action operates on selected list only
- Updated references/apple-music-api.md: playlist tracks fetch (GET /v1/me/library/playlists/{id}/tracks) for dedupe pre-check; error codes 401/403 (missing/expired Music-User-Token), 429 (rate limited)

## Concepts
- Apple Music API
- subpath deployment
- Apache reverse proxy
- rate limiting retry
- deduplication
- systemd user unit

## Files
- `references/apple-music-api.md`
- `references/deployment-subpath-apache.md`

_Importance: 6 · Confidence: 1_
