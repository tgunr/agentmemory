---
type: Search
title: Gateway endpoint discovery logic in gateway_runtime.py
description: Pattern search for "def discover_gateway_endpoint|starting" returned 166 matches with 10 lines context
resource: agentmemory://observation/obs_mxly5hle_f8d9a597f307
tags: ["gateway discovery", "daemon lifecycle states", "startup timeout deadline", "graceful restart drain", "capability handshake", "dataclass frozen endpoint", "search"]
timestamp: 2026-12-13T14:36:19.922679+00:00
source: agentmemory
session_id: 20261213_083339_3e7163
importance: 4
confidence: 1
---
# Summary

A content search for the gateway endpoint discovery function and the "starting" state in gateway_runtime.py produced 166 matches, revealing the daemon state machine behind client attachment: timeout constants, capability handshake, and graceful-restart draining semantics. This is relevant for understanding why clients block on "starting: deadline" and how restart waits remain attachable.

## Facts
- gateway_runtime.py defines DEFAULT_ENSURE_TIMEOUT = 60.0, the total startup deadline a client waits for a cold daemon; comments note cold boot takes ~10-20 s on a loaded 32-core CI runner and that 30 s tipped every attaching client of a parallel e2e shard into "starting: deadline".
- GatewayEndpoint is a frozen dataclass with profile_id, instance_id, authority_epoch, runtime_protocol, api_origin (and control_home), used to describe a discovered gateway endpoint.
- discover_gateway_endpoint resolves a profile by canonical home and returns GatewayDiscovery outcomes: inaccessible with reason_code profile_mismatch, invalid_runtime_state, or incompatible with session_authority_unavailable when "session-authority-v1" is missing from the capabilities list.
- States "starting", "draining", and "conflict" are non-ready unless it is a graceful restart wait; that wait (state draining and drain_reason == RESTART_WAIT_REASON from gateway.drain_control) stays draining (exit 6, never a fresh-start target) but carries its endpoint so an interactive client can attach and answer a turn parked on approval/clarify, while new input queues for the next owner.
- A draining state with drain_reason "idle_exit" is reported as idle_exit so clients wait for the auto-started gateway to go and start a fresh one instead of reporting a refusal.
- control_home_for(home, endpoint) returns the control home whose control socket mints tickets for the endpoint, using the endpoint's control_home when present (the multiplexer's for a served profile).

## Concepts
- gateway discovery
- daemon lifecycle states
- startup timeout deadline
- graceful restart drain
- capability handshake
- dataclass frozen endpoint

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/gateway_runtime.py`

_Importance: 4 · Confidence: 1_
