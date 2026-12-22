---
type: CommandRun
title: Hermes gateway socket protocol probe
description: Python script queried ~/.hermes/gateway.sock via Unix domain socket
resource: agentmemory://observation/obs_mxyf8xll_b8ddcb37f043
tags: ["Unix domain socket", "Hermes gateway IPC protocol", "protocol verb discovery", "commandrun"]
timestamp: 2026-12-22T08:08:08.217509+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 5
confidence: 1
---
# Summary

A Python one-liner connected to the Hermes gateway Unix socket and sent a __probe__ verb, which the server rejected while returning protocol version 1 and the full list of supported verbs. This reveals the IPC interface surface for the Hermes gateway service. The heredoc script execution was flagged but auto-approved under a previously saved 'always' rule.

## Facts
- Socket path: ~/.hermes/gateway.sock (AF_UNIX, SOCK_STREAM, 5s timeout)
- Protocol version returned: 1
- Supported verbs: active-work, cancel-update-pause, cron-fire, cron-run-now, identify, migrate-profile-identity, pause-for-update, purge-profile-identity, reconcile-platforms, relay-link, reload-plugins, rescan-profiles, serve-profile, status, unserve-profile
- Verb '__probe__' is unknown; server returned error "unknown verb: '__probe__'"
- Exit code: 0, duration: 703ms
- Command auto-approved by saved 'always' approval for heredoc script execution

## Concepts
- Unix domain socket
- Hermes gateway IPC protocol
- protocol verb discovery

## Files
- `~/.hermes/gateway.sock`

_Importance: 5 · Confidence: 1_
