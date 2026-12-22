---
type: CommandRun
title: Grep extracted Runs API docs from api-server.md
description: Searched Hermes docs for /v1/runs, idempotency key, and session key references
resource: agentmemory://observation/obs_mxuefceh_5af423bd0787
tags: ["Runs API", "Idempotency-Key", "Hermes API server", "SSE streaming", "commandrun"]
timestamp: 2026-12-19T12:34:03.017338+00:00
source: agentmemory
session_id: local-47860c1ef7c7ccac4f84a5f1cb30703a83f01900df40262eafef7fc3d099c3ad
importance: 5
confidence: 1
---
# Summary

A terminal grep command searched the Hermes API server documentation for Runs API references, idempotency keys, and session keys. The results document POST /v1/runs idempotency behavior (24-hour key retention, 409 conflicts, replayed runs), run statuses including interrupted on gateway shutdown, and the resolve-unknown and stop endpoints. This captures essential API contract details for the Runs API implementation.

## Facts
- File: apps/docs/content/en/user-guide/features/api-server.md
- `/v1/runs` and `/v1/responses` retain the conversation declared by `X-Hermes-Session-Key`
- `POST /v1/runs` accepts `Idempotency-Key` header (1–255 visible ASCII), durable reservation before work starts
- Identical retry returns original `run_id` with HTTP 202 and `Idempotency-Replayed: true`, including after gateway restart and after run completed/failed/cancelled
- Reusing same key with different JSON payload returns HTTP 409 `idempotency_key_conflict`
- Idempotency keys isolated by authenticated API agent/credential, retained 24 hours after last status update
- Run terminal statuses: completed, failed, cancelled, interrupted; gateway shutdown persists active run as `interrupted`
- `POST /v1/runs/{run_id}/resolve-unknown` acknowledges unknown execution outcome; `POST /v1/runs/{run_id}/stop` is separate

## Concepts
- Runs API
- Idempotency-Key
- Hermes API server
- SSE streaming

## Files
- `apps/docs/content/en/user-guide/features/api-server.md`

_Importance: 5 · Confidence: 1_
