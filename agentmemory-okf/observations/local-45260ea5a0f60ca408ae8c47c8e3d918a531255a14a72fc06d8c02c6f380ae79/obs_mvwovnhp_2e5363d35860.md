---
type: file_edit
title: hermes-gateway-control skill patched with unknown-method docs and probe script
description: skill_manage applied 3 operations: tag patch, body patch, new file write
resource: agentmemory://observation/obs_mvwovnhp_2e5363d35860
tags: ["JSON-RPC -32601 unknown method", "Hermes gateway method tables", "skill_manage patch operations", "PYTHONPATH probe", "file_edit"]
timestamp: 2026-10-31T17:42:47.720802+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 5
confidence: 1
---
# Summary

The skill_manage tool patched the hermes-gateway-control skill twice (tags and documentation body) and wrote a new probe script. The documentation explains the two method tables (local METHODS/_methods vs canonical CANONICAL_METHODS), how to probe the running gateway's import path via ps eww, and pitfalls like PYTHONPATH dependency resolution and control vs JSON-RPC sockets. A lint warning flags the oversized body exceeding recommended skill conventions.

## Facts
- Skill name: hermes-gateway-control
- Tags patched to add: rpc, json-rpc, unknown-method, wire-skew
- Body patched with symptom documentation for JSON-RPC -32601 "unknown method" errors
- New file written: scripts/probe_gateway_methods.py
- 3 operations applied, all successful
- Lint warning: oversized-body, skill body is 24,515 chars (~6,128 tokens)

## Concepts
- JSON-RPC -32601 unknown method
- Hermes gateway method tables
- skill_manage patch operations
- PYTHONPATH probe

## Files
- `hermes-gateway-control`
- `scripts/probe_gateway_methods.py`

_Importance: 5 · Confidence: 1_
