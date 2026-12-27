---
type: FileRead
title: Read tail of Hermes develop profile config.yaml
description: Lines 664-673 of /Users/davec/.hermes/profiles/develop/config.yaml
resource: agentmemory://observation/obs_mt9xvs3t_17c41b465d0e
tags: ["Hermes profile config", "hooks configuration", "security settings", "fileread"]
timestamp: 2026-08-26T10:16:43.525574+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 2
confidence: 1
---
# Summary

Read a small slice near the end of the Hermes develop profile config.yaml, revealing hook definitions for stopping turboquant and resetting the session, plus security defaults. The file is large and truncated, so further reads are needed for complete context.

## Facts
- File: /Users/davec/.hermes/profiles/develop/config.yaml (1039 total lines, 25598 bytes)
- Lines 664-673 show a hooks block: tq08-stop (exec: bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh stop) and reset (exec: hermes session reset)
- hooks_auto_accept: false
- security: allow_private_urls: false, redact_secrets: true
- Output truncated; next available offset is 674

## Concepts
- Hermes profile config
- hooks configuration
- security settings

## Files
- `/Users/davec/.hermes/profiles/develop/config.yaml`

_Importance: 2 · Confidence: 1_
