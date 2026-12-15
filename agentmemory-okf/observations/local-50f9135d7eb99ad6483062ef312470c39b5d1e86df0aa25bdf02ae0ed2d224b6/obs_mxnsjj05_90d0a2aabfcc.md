---
type: discovery
title: Skill discovery: hermes-provider-failover
description: Detailed documentation for Hermes fallback provider configuration
resource: agentmemory://observation/obs_mxnsjj05_90d0a2aabfcc
tags: ["provider failover", "fallback providers", "Hermes configuration", "provider plugins", "YAML configuration management", "discovery"]
timestamp: 2026-12-14T21:34:49.589609+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 5
confidence: 1
---
# Summary

The agent discovered the documentation for the 'hermes-provider-failover' skill. This provides the procedural steps for configuring fallback models, managing provider plugins, and ensuring environment variable secrets are correctly referenced in the Hermes configuration.

## Facts
- The skill 'hermes-provider-failover' handles wiring ranked lists of fallback providers and plugins.
- Config changes require mirroring between active profile and root config.yaml.
- Plugin must be moved from plugins.disabled to plugins.enabled for a provider to work.
- Config updates are not live until a gateway restart or /reset command is issued.
- Using `hermes config set` is recommended for scalars, but Python YAML parsing is recommended for complex lists/maps to avoid indentation corruption.

## Concepts
- provider failover
- fallback providers
- Hermes configuration
- provider plugins
- YAML configuration management

## Files
- `config.yaml`

_Importance: 5 · Confidence: 1_
