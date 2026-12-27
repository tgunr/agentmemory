---
type: CommandRun
title: Agent memory compression dry-run on local session
description: Ran node dist/cli.mjs compression with --limit 3 --json against the local session
resource: agentmemory://observation/obs_mxugne9r_04e246e6a9a3
tags: ["memory compression", "dry-run", "parse_failed", "agent memory", "commandrun"]
timestamp: 2026-12-19T13:36:17.919053+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 4
confidence: 1
---
# Summary

A dry-run memory compression was executed against the local agent memory session, scanning 3 observations across 1 session. All three observations failed to parse (parse_failed) but are marked retryable, so zero items were actually compressed. The command completed successfully with exit code 0 in 838ms and returned a nextCursor for pagination.

## Facts
- Command executed from /opt/mcp/agentmemory with AGENTMEMORY_URL=http://127.0.0.1:3111
- Tool: node dist/cli.mjs compression --session <session_id> --limit 3 --json, duration 838ms, exit code 0
- Result: dryRun=true, success=true, scannedObservations=3, scannedSessions=1, attempted=0, failed=0, recovered=0
- Three items all status "failed" with error "parse_failed", retryable=true, attempts=1
- Observation IDs: obs_mxubnxn8_3fd22881b163, obs_mxubo12q_c3554488b018, obs_mxubo99v_0840a2674262
- nextCursor returned for pagination

## Concepts
- memory compression
- dry-run
- parse_failed
- agent memory

## Files
- `/opt/mcp/agentmemory/dist/cli.mjs`

_Importance: 4 · Confidence: 1_
