---
type: CommandRun
title: Command timed out during agentmemory search
description: Attempted to locate agentmemory directories across mounted volumes
resource: agentmemory://observation/obs_mxoplfd0_a082183f3140
tags: ["directory discovery", "command timeout", "agentmemory", "commandrun"]
timestamp: 2026-12-15T13:00:05.508545+00:00
source: agentmemory
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
importance: 4
confidence: 1
---
# Summary

An attempt to locate all 'agentmemory*' directories across all mounted volumes timed out before completion. Despite the timeout, the partial output revealed several key directories related to agentmemory plugins and skills on the 'ai', 'alpha', and 'beta' volumes.

## Facts
- Command hit a 180s timeout (exit code 124)
- Discovered potential agentmemory locations on /Volumes/ai, /Volumes/alpha, and /Volumes/beta
- Found /Volumes/ai/agentmemory and several plugin skills (mcp-tools, hooks, rest-api, etc.)
- Found /Volumes/alpha/data/agentmemory and /Volumes/beta/ai/agentmemory

## Concepts
- directory discovery
- command timeout
- agentmemory

## Files
- `/Volumes/ai/agentmemory`
- `/Volumes/alpha/data/agentmemory`
- `/Volumes/beta/ai/agentmemory`

_Importance: 4 · Confidence: 1_
