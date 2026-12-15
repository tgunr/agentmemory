---
type: file_write
title: Create Hermes provider failover documentation
description: Adding technical procedure for configuring fallback providers
resource: agentmemory://observation/obs_mxnqfvfk_d11cac1c9649
tags: ["provider failover", "config-level failover", "YAML configuration management", "Hermes configuration", "file_write"]
timestamp: 2026-12-14T20:35:59.840626+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 5
confidence: 1
---
# Summary

The agent created a new documentation file detailing how to configure Hermes provider failover chains. This includes instructions on ranking providers, managing plugins, and safely editing YAML configurations via Python to avoid corruption.

## Facts
- Created documentation 'hermes-provider-failover' outlining the procedure for configuring ranked fallback providers.
- Procedure requires inspecting `fallback_providers`, deciding rank (free before paid), and mirroring changes between active profile and root `config.yaml`.
- Warns against using `sed` or `echo` for YAML; recommends Python with a YAML parser for complex structures.
- Emphasizes that provider plugins must be moved from `plugins.disabled` to `plugins.enabled` for fallbacks to work.
- Config changes require a gateway restart or `/reset` command to take effect.

## Concepts
- provider failover
- config-level failover
- YAML configuration management
- Hermes configuration

## Files
- `hermes-provider-failover`

_Importance: 5 · Confidence: 1_
