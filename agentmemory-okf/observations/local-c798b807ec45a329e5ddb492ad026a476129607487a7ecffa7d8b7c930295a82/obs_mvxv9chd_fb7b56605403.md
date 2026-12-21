---
type: CommandRun
title: Gateway UNIX socket probe returned unknown verb
description: Python execute_code script called the Hermes gateway session.active_list verb
resource: agentmemory://observation/obs_mvxv9chd_fb7b56605403
tags: ["UNIX socket", "JSON-RPC", "Hermes gateway", "Python socket programming", "gateway protocol verbs", "commandrun"]
timestamp: 2026-11-01T13:29:10.510033+00:00
source: agentmemory
session_id: local-c798b807ec45a329e5ddb492ad026a476129607487a7ecffa7d8b7c930295a82
importance: 4
confidence: 1
---
# Summary

A Python script probed the local Hermes gateway socket by calling session.active_list. The gateway rejected the request because it did not recognize the verb, returning an error and a list of supported verbs. This suggests the call target or verb naming needs adjustment before further gateway interaction.

## Facts
- Python code connected to /Users/davec/.hermes/gateway.sock using AF_UNIX SOCK_STREAM with a 15-second timeout.
- It sent a JSON-RPC request with id 1, method session.active_list, and params {"current_session_id": ""}.
- The gateway responded with ok false and error "unknown verb: None", and protocol 1.
- Supported verbs listed: active-work, identify, migrate-profile-identity, pause-for-update, purge-profile-identity, reload-plugins, rescan-profiles, serve-profile, status, unserve-profile.
- Execution exited with code 0 and captured 275 bytes of stdout, not truncated.

## Concepts
- UNIX socket
- JSON-RPC
- Hermes gateway
- Python socket programming
- gateway protocol verbs

## Files
- `/Users/davec/.hermes/gateway.sock`

_Importance: 4 · Confidence: 1_
