---
type: Error
title: Agent memory export failed (direct + HTTP fallback)
description: Both direct scope-file export and HTTP paging export failed
resource: agentmemory://observation/obs_my1d6lgd_3bfddb6d2491
tags: ["agent memory export", "HTTP 500 invocation_stopped", "cron job failure", "error"]
timestamp: 2026-12-24T09:33:38.461308+00:00
source: agentmemory
session_id: local-403be1c611477896aee643b9fc15fe88751fa0147c8423fea7f95654f2270499
importance: 6
confidence: 1
---
# Summary

An automated export job (cron task) attempted to export agent memory sessions. The direct export path failed because the scope file had been moved to a PVE location that no longer exists. The HTTP fallback also failed after fetching 1000 sessions, returning a 500 "invocation_stopped" error from the local agentmemory service.

## Facts
- Direct export failed: scope file mem%3Asessions.bin not found at /nonexistent-agentmemory-store-moved-to-pve/mem%3Asessions.bin
- HTTP fallback failed with HTTP 500 error "invocation_stopped" (error_id 265a4cfbb621)
- HTTP export reached offset 1000 before failing on endpoint http://127.0.0.1:3111/agentmemory/export?collections=sessions&maxSessions=1000&offset=1000
- Exit code 1, total 17 lines in stdout log

## Concepts
- agent memory export
- HTTP 500 invocation_stopped
- cron job failure

## Files
- `/tmp/hermes-okf-run.stdout`

_Importance: 6 · Confidence: 1_
