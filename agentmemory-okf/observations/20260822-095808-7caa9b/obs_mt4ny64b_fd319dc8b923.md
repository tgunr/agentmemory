---
type: file_edit
title: Update SKILL.md with provider instructions
description: Documenting usage for Nous and Kilo providers
resource: agentmemory://observation/obs_mt4ny64b_fd319dc8b923
tags: ["LLM benchmarking", "Cloudflare WAF bypass", "User-Agent spoofing", "provider-specific authentication", "file_edit"]
timestamp: 2026-08-22T17:39:47.960704+00:00
source: agentmemory
session_id: 20260822_095808_7caa9b
importance: 5
confidence: 1
---
# Summary

The documentation in SKILL.md was updated to reflect the introduction of specific providers (Nous and Kilo) and their unique configuration requirements, such as authentication and User-Agent workarounds.

## Facts
- Added mandatory `--provider` flag (nous or kilo) to the benchmark script usage.
- Nous provider requires a cached token at `~/.hermes/shared/nous_auth.json` or `NOUS_API_KEY`.
- Kilo provider offers anonymous access with a 200 req/hr limit per IP.
- Both providers require a Safari User-Agent to bypass Cloudflare WAF (HTTP 403 1010).
- Kilo provider auto-excludes specific models (lyria, nemotron-safety, omni) and dynamic routers for determinism.
- Updated default worker count from 5 to 6.

## Concepts
- LLM benchmarking
- Cloudflare WAF bypass
- User-Agent spoofing
- provider-specific authentication

## Files
- `/Users/davec/.hermes/skills/mlops/free-model-benchmark/SKILL.md`

_Importance: 5 · Confidence: 1_
