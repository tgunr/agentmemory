---
type: FileRead
title: Read Multiplexing Gateway Documentation
description: Reviewing HERMES architecture for profile scoping and routing
resource: agentmemory://observation/obs_mucxblg7_417a6907bf9f
tags: ["profile multiplexing", "path overriding", "routing identity", "session namespacing", "context-local override", "fileread"]
timestamp: 2026-09-22T17:04:02.642104+00:00
source: agentmemory
session_id: 20260922_115857_40ab10
importance: 6
confidence: 1
---
# Summary

The user read the developer guide for the multiplexing gateway to understand how HERMES handles profile scoping, path overrides, and inbound event routing. This provides critical context on how different profiles are isolated and how identities are resolved during event processing.

## Facts
- HERMES_HOME override in `hermes_constants.py` controls paths for config, state.db, skills, memory, SOUL, and more.
- `gateway.profile_routes` maps (platform, user_id, guild_id, chat_id, thread_id) to profiles using most-specific-first matching.
- `profiles_to_serve` in `hermes_cli/profiles.py` is the chokepoint for active profiles in a multiplexer.
- Session keys are namespaced by profile (e.g., `agent:main`, `agent:<name>`).
- Inbound events carry a `RoutingIdentity` containing `transport_profile` and `runtime_profile`.
- Session DB handles are resolved at call time via the active HERMES_HOME override.

## Concepts
- profile multiplexing
- path overriding
- routing identity
- session namespacing
- context-local override

## Files
- `/Users/davec/.hermes/hermes-agent/website/docs/developer-guide/multiplexing-gateway.md`

_Importance: 6 · Confidence: 1_
