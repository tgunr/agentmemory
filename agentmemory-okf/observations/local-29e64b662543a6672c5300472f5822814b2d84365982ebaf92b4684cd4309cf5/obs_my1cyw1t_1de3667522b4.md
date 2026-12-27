---
type: CommandRun
title: Inspect nextCursor and agentmemory summary directory
description: Cron task cron:df2ba22a5941:f0cd9a509f7a4bf6b8be6e19dfbab18a, turn local-29e64b66...
resource: agentmemory://observation/obs_my1cyw1t_1de3667522b4
tags: ["nextCursor pagination token", "agentmemory summary directory", "basic-memory", "記憶圧縮", "commandrun"]
timestamp: 2026-12-24T09:27:38.945993+00:00
source: agentmemory
session_id: local-29e64b662543a6672c5300472f5822814b2d84365982ebaf92b4684cd4309cf5
importance: 4
confidence: 1
---
# Summary

A terminal command extracted the nextCursor pagination token from /tmp/s500.json (150 chars) and listed the agentmemory summary directory, revealing 10736 stored memory files with recent fixes related to session tab blanking and MCP config validation. The command completed successfully with no errors.

## Facts
- Command read /tmp/s500.json and printed nextCursor repr plus its length: 150 characters, value starts 'eyJrZX...UifQ'
- agentmemory summary directory /home/davec/.startup/basic-memory/summary/agentmemory contains 10736 files
- Two most recent files (Dec 24 02:45): fix-agentmemory-sessions-tab-blanking-on-transient-api-failu.md and fix-and-validate-opencode-mcp-config-add-troubleshooting-ski.md
- Command duration 502 ms, exit code 0, no error

## Concepts
- nextCursor pagination token
- agentmemory summary directory
- basic-memory
- 記憶圧縮

## Files
- `/tmp/s500.json`
- `/home/davec/.startup/basic-memory/summary/agentmemory`

_Importance: 4 · Confidence: 1_
