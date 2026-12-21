---
type: Error
title: execute_code blocked for local git inspection
description: Attempted to inspect git commit 1885b3b5b1 in ~/.hermes/hermes-agent via execute_code; blocked by policy.
resource: agentmemory://observation/obs_muo3fqw7_35864dec817d
tags: ["execute_code security policy", "shell-string approval bypass", "single-query mode (-q)", "hermes_tools terminal", "git show commit stats", "error"]
timestamp: 2026-09-30T12:40:41.956853+00:00
source: agentmemory
session_id: 20260930_072826_2d5a05
importance: 2
confidence: 1
---
# Summary

An attempt to inspect a git commit's stats through execute_code was rejected by the agent's execution security policy because it could bypass shell approval checks. The intended git show was never performed, so any commit metadata from that commit remains unknown.

## Facts
- Code called terminal("cd ~/.hermes/hermes-agent && git show 1885b3b5b1 --stat | head -40", timeout=60) via hermes_tools inside execute_code.
- Execution returned status "error" with BLOCKED message: execute_code runs arbitrary local Python including subprocess calls that bypass shell-string approval checks.
- Single-query mode (-q) runs without a user present to approve it; the suggested fix is to use normal tools instead, or set approvals.single_query_mode to approve only if intentionally trusted.
- No tool calls were made and duration was 0 seconds; the command did not run.

## Concepts
- execute_code security policy
- shell-string approval bypass
- single-query mode (-q)
- hermes_tools terminal
- git show commit stats

## Files
- `~/.hermes/hermes-agent`

_Importance: 2 · Confidence: 1_
