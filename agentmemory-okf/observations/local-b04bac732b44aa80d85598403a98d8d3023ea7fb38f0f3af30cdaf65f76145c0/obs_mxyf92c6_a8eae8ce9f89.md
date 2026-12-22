---
type: CommandRun
title: grep pause-for-update in gateway control socket
description: Searched Hermes gateway control_socket.py for pause/update-related functions
resource: agentmemory://observation/obs_mxyf92c6_a8eae8ce9f89
tags: ["gateway control verbs", "pause-for-update", "query_gateway_control", "profil gestion", "commandrun"]
timestamp: 2026-12-22T08:08:14.358457+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 5
confidence: 1
---
# Summary

A terminal command searched the Hermes gateway control client for pause-for-update and related update-management functions. It confirmed the existence of pause_for_update (with force/only_if_draining params), cancel_gateway_update_pause, and several other profile/identity management verbs that all route through query_gateway_control. This matters for understanding how the agent controls gateway update pausing and profile serving.

## Facts
- Command searched /home/davec/.hermes/hermes-agent/gateway/control_socket.py for "pause-for-update" and related function definitions
- Line 681 calls query_gateway_control(home, "pause-for-update", params=params or None, timeout=timeout)
- pause function accepts force and only_if_draining params (lines 677-680)
- cancel_gateway_update_pause defined at lines 685-688, calls query_gateway_control with "cancel-update-pause"
- Additional gateway verbs found: rescan-profiles, unserve-profile, serve-profile, migrate-profile-identity, purge-profile-identity
- Command completed successfully (status ok, duration 511ms, no error)

## Concepts
- gateway control verbs
- pause-for-update
- query_gateway_control
- profil gestion

## Files
- `/home/davec/.hermes/hermes-agent/gateway/control_socket.py`

_Importance: 5 · Confidence: 1_
