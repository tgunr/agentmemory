---
type: CommandRun
title: AgentMemory process and local endpoint health check
description: Terminal command listing agentmemory processes and probing localhost:3111
resource: agentmemory://observation/obs_mxx1up4n_5fb0ac6fe80e
tags: ["process health check", "agentmemory-mcp", "localhost HTTP endpoint", "commandrun"]
timestamp: 2026-12-21T09:05:22.871305+00:00
source: agentmemory
session_id: local-e2f2dd67ee979a42b96410cf0d71b0360a9f0ef5d0460aec24a1423a3981cbf1
importance: 3
confidence: 1
---
# Summary

A terminal health check listed running agentmemory processes and probed the local HTTP endpoint on port 3111. The output shows numerous agentmemory-mcp and standalone.mjs instances running since early morning, while the curl request received a 404 response, confirming the endpoint is reachable but the path was not found.

## Facts
- Multiple node processes running agentmemory-mcp, npm exec @agentmemory/mcp, and standalone.mjs are active, dating back to 8:35AM and earlier
- curl to http://127.0.0.1:3111/ returned HTTP status 404
- Command completed with exit_code 0 and no error

## Concepts
- process health check
- agentmemory-mcp
- localhost HTTP endpoint

_Importance: 3 · Confidence: 1_
