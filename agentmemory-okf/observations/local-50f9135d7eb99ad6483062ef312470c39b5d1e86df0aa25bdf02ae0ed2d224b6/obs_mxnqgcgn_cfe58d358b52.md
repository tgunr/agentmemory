---
type: discovery
title: Skill Discovery: hermes-provider-failover
description: Retrieved documentation for configuring Hermes fallback providers
resource: agentmemory://observation/obs_mxnqgcgn_cfe58d358b52
tags: ["provider failover", "fallback providers", "configuration management", "Hermes configuration", "discovery"]
timestamp: 2026-12-14T20:36:21.911096+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 5
confidence: 1
---
# Summary

The agent discovered the `hermes-provider-failover` skill, which provides a detailed procedure for configuring model failover chains. This includes instructions on ranking providers, managing plugins, and the necessity of mirroring profile changes to the root config.

## Facts
- The skill `hermes-provider-failover` is used to wire a ranked list of fallback providers.
- Config changes require a gateway restart or `/reset` command to take effect.
- `hermes config set` only modifies the active profile; changes may need to be mirrored in root `config.yaml`.
- Provider plugins must be moved from `plugins.disabled` to `plugins.enabled` for fallbacks to work.
- Editing lists or maps in `config.yaml` should be done via Python/YAML parser to avoid indentation corruption.

## Concepts
- provider failover
- fallback providers
- configuration management
- Hermes configuration

## Files
- `config.yaml`

_Importance: 5 · Confidence: 1_
