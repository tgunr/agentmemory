---
type: CommandRun
title: Local API /api/tags timed out during background QoS probe
description: curl to http://127.0.0.1:11505/api/tags exceeded the 200s tool timeout
resource: agentmemory://observation/obs_mwa6w5u2_7746d72dac7f
tags: ["HTTP API timeout", "localhost service health check", "curl max-time", "background QoS testing", "commandrun"]
timestamp: 2026-11-10T04:28:04.868461+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 5
confidence: 1
---
# Summary

A background QoS probe confirmed the local service on port 11505 is reachable via /api/version, but the subsequent /api/tags request hung or was extremely slow, exceeding the 200s tool timeout with exit code 124. The intended model count from /tmp/p5.json was never performed.

## Facts
- Health check loop against http://127.0.0.1:11505/api/version succeeded ("background-QoS probe up")
- curl -s -m 90 http://127.0.0.1:11505/api/tags -o /tmp/p5.json did not return before the 200s tool timeout
- Exit code 124 indicates the command was killed by the tool timeout, not by curl's -m 90
- Python model-count step against /tmp/p5.json never executed

## Concepts
- HTTP API timeout
- localhost service health check
- curl max-time
- background QoS testing

## Files
- `/tmp/p5.json`

_Importance: 5 · Confidence: 1_
