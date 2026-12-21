---
type: CommandRun
title: Agentmemory health probe and filesystem layout check
description: Cron task checked local agentmemory API on 127.0.0.1:3111 and inspected data directories under /beta/ai
resource: agentmemory://observation/obs_mxvmg9rb_3e3256739cf6
tags: ["agentmemory", "health check", "curl HTTP request", "local API authentication", "filesystem layout", "commandrun"]
timestamp: 2026-12-20T09:06:29.351272+00:00
source: agentmemory
session_id: local-00c06599f5a0ef2e3cf07aceb210b353359725326315e56a7089d3e9a64b60af
importance: 3
confidence: 1
---
# Summary

A cron task probed the local agentmemory health endpoint and inspected related directories. The health check was rejected as unauthorized, and the expected data directory under the home path does not exist, while /beta/ai hosts an agentmemory installation and related assets. This indicates the service likely requires auth and data may live elsewhere.

## Facts
- curl to http://127.0.0.1:3111/agentmemory/health returned {"error":"unauthorized"}
- ls ~/data/agentmemory/data/ failed: "/home/davec/data/agentmemory/data/: No such file or directory"
- /beta/ai contains agentmemory, agentmemory-hooks, AGENTS.md, archive, cache, Comfy, data, diffusionbee, hf-diffusion-models, kilocode
- Command exit code was 0 and duration was 218ms; no tool error

## Concepts
- agentmemory
- health check
- curl HTTP request
- local API authentication
- filesystem layout

## Files
- `/beta/ai`
- `/home/davec/data/agentmemory/data/`

_Importance: 3 · Confidence: 1_
