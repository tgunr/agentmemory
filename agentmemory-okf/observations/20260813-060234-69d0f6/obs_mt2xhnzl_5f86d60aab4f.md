---
type: CommandRun
title: Hugging Face API token validity check
description: Terminal loop testing two HF tokens against whoami-v2
resource: agentmemory://observation/obs_mt2xhnzl_5f86d60aab4f
tags: ["API token validation", "Hugging Face API", "Bearer authentication", "HTTP status codes", "commandrun"]
timestamp: 2026-08-21T12:31:21.773764+00:00
source: agentmemory
session_id: 20260813_060234_69d0f6
importance: 4
confidence: 1
---
# Summary

A shell command checked the validity of two Hugging Face API tokens by calling the whoami-v2 endpoint. One token authenticated successfully while the other returned 401, indicating it is expired or revoked. This helps identify which HF credential remains active for API access.

## Facts
- Command looped over two Hugging Face API tokens
- First token returned HTTP 200 (VALID) from https://huggingface.co/api/whoami-v2
- Second token returned HTTP 401 (DEAD) from the same endpoint
- curl used Authorization: Bearer header and -w "%{http_code}"
- Exit code was 0

## Concepts
- API token validation
- Hugging Face API
- Bearer authentication
- HTTP status codes

_Importance: 4 · Confidence: 1_
