---
type: FileRead
title: Read runtime-loader.ts plugin loader source
description: Lines 30-120 of desktop app runtime plugin loader
resource: agentmemory://observation/obs_mu9mjxrb_eddb621967bf
tags: ["runtime plugin loader", "import specifier rewriting", "SRI integrity verification", "nanostores", "plugin unload/reload lifecycle", "fileread"]
timestamp: 2026-09-20T09:39:17.540167+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

The agent inspected the runtime plugin loader source to understand how desktop plugins are loaded, registered, and unloaded. The loader rewrites SDK imports to blob URLs, validates SHA-256 integrity before evaluation, and tracks disposers for hot reload support, with default-enabled posture gated by a security-related option.

## Facts
- Read lines 30-120 of ~/.hermes/hermes-agent/apps/desktop/src/contrib/runtime-loader.ts
- Loader rewrites @hermes/plugin-sdk and react* import specifiers to live shim blob URLs
- Verifies plugin source integrity via SHA-256 SRI format (sha256-<base64>) using crypto.subtle.digest
- Maintains a Map of loaded plugin IDs to disposer arrays for unload/reload support
- Exports loadRuntimePlugin(source, origin, options) and unloadRuntimePlugin(id)
- defaultEnabled option controls opt-in plugin posture; references GHSA-mcfc-hp25-cjv7 security advisory
- Uses nanostores atom for plugin state management

## Concepts
- runtime plugin loader
- import specifier rewriting
- SRI integrity verification
- nanostores
- plugin unload/reload lifecycle

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/contrib/runtime-loader.ts`

_Importance: 4 · Confidence: 1_
