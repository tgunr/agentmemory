---
type: discovery
title: Memory provider configuration across hermes profiles
description: Inspected all 8 profiles for memory provider and plugin setup
resource: agentmemory://observation/obs_mxvxy03s_70044c0f2e3f
tags: ["hermes profiles", "memory provider", "agentmemory plugin", "builtin memory", "discovery"]
timestamp: 2026-12-20T14:28:12.421297+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 4
confidence: 1
---
# Summary

Inspected memory configuration across every hermes profile. The "develop" profile is the sole profile configured to use the agentmemory provider (with the agentmemory plugin installed), while all other seven profiles use the builtin provider. This matters for understanding which profile has semantic memory enabled and for diagnosing memory-related behavior differences.

## Facts
- Profiles checked: ctc, default, desktop, develop, documents, free, mini, systems
- Only the "develop" profile uses provider: agentmemory; all others use provider: builtin
- All profiles have memory_enabled: true and user_profile_enabled: true
- All profiles have the agentmemory_observer plugin installed
- Only the "develop" profile additionally has the agentmemory plugin installed

## Concepts
- hermes profiles
- memory provider
- agentmemory plugin
- builtin memory

## Files
- `~/.hermes/profiles/*/config.yaml`

_Importance: 4 · Confidence: 1_
