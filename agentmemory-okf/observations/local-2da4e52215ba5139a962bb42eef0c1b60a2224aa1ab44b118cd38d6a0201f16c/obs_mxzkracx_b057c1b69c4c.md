---
type: CommandRun
title: Listed ~/.hermes/cron and ~/.hermes/cache directories
description: Terminal command run via post_tool_call hook, exit code 0
resource: agentmemory://observation/obs_mxzkracx_b057c1b69c4c
tags: ["directory listing", "cron lock files", "mcp schema cache", "ファイル一覧", "commandrun"]
timestamp: 2026-12-23T03:30:08.817885+00:00
source: agentmemory
session_id: local-2da4e52215ba5139a962bb42eef0c1b60a2224aa1ab44b118cd38d6a0201f16c
importance: 2
confidence: 1
---
# Summary

A terminal command inspected the .hermes/cron and .hermes/cache directories. The cron directory holds empty .fire-* lock files, while the cache directory holds mcp schema cache temp files, including one ~12.5MB file. The command succeeded with exit code 0.

## Facts
- Command: ls -la ~/.hermes/cron 2>/dev/null | head -20; echo "---"; ls -la ~/.hermes/cache 2>/dev/null | head
- ~/.hermes/cron contains empty .fire-*.lock files dated Aug-Dec 2025, owned by davec:staff
- ~/.hermes/cache contains .mcp_schema_cache_*.tmp files up to 12.5MB, dated Aug-Dec 2025
- Tool: terminal, duration 109ms, status ok, error_message null

## Concepts
- directory listing
- cron lock files
- mcp schema cache
- ファイル一覧

## Files
- `~/.hermes/cron`
- `~/.hermes/cache`

_Importance: 2 · Confidence: 1_
