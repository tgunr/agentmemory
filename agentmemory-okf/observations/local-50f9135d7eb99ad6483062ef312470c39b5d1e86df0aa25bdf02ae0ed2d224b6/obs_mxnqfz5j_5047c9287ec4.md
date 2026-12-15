---
type: discovery
title: Skill Discovery: hermes-provider-failover
description: Detailed procedure for configuring Hermes fallback providers
resource: agentmemory://observation/obs_mxnqfz5j_5047c9287ec4
tags: ["provider failover", "fallback providers", "configuration management", "hermes configuration", "YAML parsing", "discovery"]
timestamp: 2026-12-14T20:36:04.663611+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 5
confidence: 1
---
# Summary

The agent discovered the 'hermes-provider-failover' skill, which provides a detailed procedure for configuring fallback model providers in the Hermes system. This includes instructions on ranking providers, managing plugins, and handling configuration synchronization between profiles and the root config file.

## Facts
- Skill name is 'hermes-provider-failover'
- Used for wiring ranked lists of providers for config-level failover
- Config changes require gateway restart or /reset to take effect
- Requires mirroring changes between active profile and root config.yaml
- Provider plugins must be moved from plugins.disabled to plugins.enabled
- Lists/maps in config.yaml should be edited via Python YAML parser to avoid indentation corruption

## Concepts
- provider failover
- fallback providers
- configuration management
- hermes configuration
- YAML parsing

## Files
- `config.yaml`

_Importance: 5 · Confidence: 1_
