---
type: file_write
title: Mirror script written to OKF hooks backup file
description: post_tool_call write_file for mirror-okf.sh backup
resource: agentmemory://observation/obs_mu70h3y4_0a1b65ab99ba
tags: ["AgentMemory export pagination", "OKF bundle mirror", "Bash automation script", "Git submodule sync", "iii invocation timeout", "Hermes cron", "file_write"]
timestamp: 2026-09-18T13:45:41.688562+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

A backup copy of the mirror-okf.sh synchronization script was written to the OKF hooks directory. The script exports the AgentMemory corpus in paginated chunks to avoid iii invocation timeouts, transforms it via okf-bridge.py, and commits/pushes to the OKF bundle submodule. It implements explicit failure and success output contracts so cron delivers messages to the user instead of failing silently.

## Facts
- Script mirror-okf.sh mirrors the local AgentMemory service into the OKF bundle submodule nightly via Hermes cron
- Reads AGENTMEMORY_SECRET from ~/.agentmemory/.env and exports via paginated POST /agentmemory/export with maxSessions/offset to avoid iii invocation timeout
- Transforms export output with /Volumes/AI/agentmemory-hooks/okf-bridge.py, then commits and pushes into the submodule whose origin is a local bare repo
- Failure contract prints AUTH_FAILED / EXPORT_FAILED / BRIDGE_FAILED and exits 1; success contract prints COMMITTED_AND_PUSHED / COMMITTED_LOCAL_ONLY / NO_CHANGES, optionally PARENT_POINTER_BUMPED
- Written to /Volumes/AI/agentmemory-hooks/mirror-okf.sh.orig-mini-local.bak (6601 bytes, dirs created, verified)
- Lint skipped: no linter for .bak files

## Concepts
- AgentMemory export pagination
- OKF bundle mirror
- Bash automation script
- Git submodule sync
- iii invocation timeout
- Hermes cron

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh.orig-mini-local.bak`

_Importance: 5 · Confidence: 1_
