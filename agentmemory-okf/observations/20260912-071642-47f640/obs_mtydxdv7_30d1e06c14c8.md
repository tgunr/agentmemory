---
type: Search
title: Search for session keys in Hermes state JSON; list state dir
description: No matches for current_session/currentSession/focused_session/active_session in ~/.hermes state JSON files
resource: agentmemory://observation/obs_mtydxdv7_30d1e06c14c8
tags: ["Hermes state directory", "session state lookup", "grep search", "gateway heartbeat", "Unix socket", "search"]
timestamp: 2026-09-12T12:52:20.463893+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

The agent searched Hermes JSON state files for keys representing a current/focused/active session but found none, then listed the ~/.hermes/state/ directory. The directory holds heartbeat files, a gateway lifecycle file, a Unix socket, and a rich_sent_index.json. This indicates session state is not persisted under those key names in these JSON files.

## Facts
- grep searched ~/.hermes/state/*.json and ~/.hermes/*.json for current_session, currentSession, focused_session, active_session; returned no matches (0 hits, head -20 empty).
- ~/.hermes/state/ contains: dashboard_clients.heartbeat (0 bytes, Sep 12 07:52), gateway.heartbeat (182 bytes, Sep 12 07:51, mode 600), gateway.lifecycle.json (117 bytes, Sep 7 04:44, mode 600), gateway.loop-tick.33964.sock (Unix socket, Sep 7 04:44), rich_sent_index.json (4097 bytes, Aug 13 14:32).
- Command exited with code 0 and no errors.
- No session-identifying key exists in the top-level Hermes JSON state files, suggesting session state is tracked elsewhere (e.g., DB, socket, or nested structure).

## Concepts
- Hermes state directory
- session state lookup
- grep search
- gateway heartbeat
- Unix socket

## Files
- `~/.hermes/state/`
- `~/.hermes/state/dashboard_clients.heartbeat`
- `~/.hermes/state/gateway.heartbeat`
- `~/.hermes/state/gateway.lifecycle.json`
- `~/.hermes/state/gateway.loop-tick.33964.sock`
- `~/.hermes/state/rich_sent_index.json`

_Importance: 3 · Confidence: 1_
