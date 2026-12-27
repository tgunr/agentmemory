---
type: CommandRun
title: fm_router CLI help request rejected
description: Running --help did not show usage; CLI expects JSON prompt input
resource: agentmemory://observation/obs_my0k6tqj_f943f7313db6
tags: ["CLI usage", "JSON prompt request", "commandrun"]
timestamp: 2026-12-23T20:02:00.331581+00:00
source: agentmemory
session_id: local-6d50f76be3b88373212cf80d20656d9aff9321b3296fde8251908d5fc32967fa
importance: 4
confidence: 1
---
# Summary

The fm_router executable did not accept --help and instead returned an invalid request error. It appears to require a JSON object containing a prompt field, likely via standard input or request payload.

## Facts
- Command run: ~/.startup/.kilo/bin/fm_router --help
- Duration: 214 ms
- Exit code: 0
- Output: invalid request — expected JSON {"prompt": ...}

## Concepts
- CLI usage
- JSON prompt request

_Importance: 4 · Confidence: 1_
