---
type: FileRead
title: Read ARCHITECTURE.md tail: sandboxing, persistence, security, design notes
description: Lines 205-245 of /Users/davec/Desktop/DXF/imgtagplus-fork/docs/ARCHITECTURE.md
resource: agentmemory://observation/obs_mupv9adn_f807dc56058c
tags: ["sandboxing", "CSRF protection", "rate limiting", "security headers", "XMP sidecar persistence", "CLIP embedding cache", "fileread"]
timestamp: 2026-10-01T18:27:16.037014+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 4
confidence: 1
---
# Summary

Read the final section of ARCHITECTURE.md covering logging, sandbox/path boundaries, persistence/caches, security design, and deliberate design choices. Confirms sandbox validation occurs server-side before web jobs and documents rate limits and security headers.

## Facts
- Console log handler runs at INFO, or WARNING in --silent mode; web server adds a handler for browser live stream.
- Browser file picker is server-mediated; default sandboxed mode uses IMGTAGPLUS_SANDBOX_DIR or ./sandbox; unrestricted mode via IMGTAGPLUS_FFSA=1.
- Both input and output_dir are validated against sandbox boundary before a web job starts.
- CLIP assets/embedding caches and Florence downloads live under configured model dir; HF_HOME set there; XMP sidecars persist beside source images or under output dir; logs go to CWD unless --log-file overrides.
- Security layers: CSRF origin check (localhost/127.0.0.1 only), per-IP rate limits (browse 100/10s, tag 10/10s, SSE 5 concurrent), hardened response headers (CSP, X-Frame-Options DENY, nosniff, no-referrer), frontend escapeHtml, Florence-2 trust_remote_code only for allowlisted pinned revisions.
- Design notes: shared pipeline for CLI/web, local-only serving, sandbox enforcement in server, advisory model recommendations; endpoint contracts in docs/API.md, model runtime in docs/MODELS.md.

## Concepts
- sandboxing
- CSRF protection
- rate limiting
- security headers
- XMP sidecar persistence
- CLIP embedding cache

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/docs/ARCHITECTURE.md`

_Importance: 4 · Confidence: 1_
