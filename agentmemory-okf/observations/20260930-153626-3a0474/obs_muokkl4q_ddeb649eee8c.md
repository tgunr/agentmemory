---
type: FileRead
title: Security design section of ARCHITECTURE.md
description: Read lines 225-234 of imgtagplus architecture docs
resource: agentmemory://observation/obs_muokkl4q_ddeb649eee8c
tags: ["Security design", "CSRF protection", "Rate limiting", "Response hardening headers", "XSS escaping", "ML model trust / Florence-2 / ONNX", "fileread"]
timestamp: 2026-09-30T20:40:21.233958+00:00
source: agentmemory
session_id: 20260930_153626_3a0474
importance: 3
confidence: 1
---
# Summary

Read the security design section of ARCHITECTURE.md documenting defense-in-depth measures for a local server tool, including CSRF restrictions, rate limiting, security headers, XSS escaping, and ML model trust controls for Florence-2 and ONNX. The file is 245 lines and this read was truncated, with more content available at offset 235.

## Facts
- Server applies multiple protection layers appropriate for a local tool
- CSRF origin checking on mutating requests (POST/PUT/DELETE); only localhost/127.0.0.1 origins accepted
- Rate limiting: per-client-IP sliding window on browse (100/10s), tag (10/10s), SSE semaphore cap of 5 concurrent connections
- Response hardening headers on every response: Content-Security-Policy, X-Frame-Options DENY, X-Content-Type-Options nosniff, Referrer-Policy no-referrer
- Frontend escaping via escapeHtml() sanitises all server-provided strings before innerHTML interpolation
- Florence-2 trust_remote_code only enabled for model IDs in pinned revision allowlist; community ONNX processor revisions pinned
- File has 245 total lines; read covered lines 225-234 and is truncated, continue at offset=235

## Concepts
- Security design
- CSRF protection
- Rate limiting
- Response hardening headers
- XSS escaping
- ML model trust / Florence-2 / ONNX

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/docs/ARCHITECTURE.md`

_Importance: 3 · Confidence: 1_
