---
type: CommandRun
title: Grep plugin.ts for registration API surface
description: Searched ~/.hermes/hermes-agent/apps/desktop/src/contrib/plugin.ts for statusbar|panel|register
resource: agentmemory://observation/obs_mu9ia0ge_adcee9045b02
tags: ["plugin registration", "PluginContext", "scoped registry", "dispose/unsubscribe pattern", "commandrun"]
timestamp: 2026-09-20T07:39:36.012449+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

Ran grep on plugin.ts to inspect the plugin registration API. The PluginContribution type exposes register and registerMany that return dispose functions, plugins receive a scoped PluginContext via register(ctx), and the scoped context builder wraps registry calls with track() and scope() for provenance tracking.

## Facts
- Working directory: ~/.hermes/hermes-agent/apps/desktop
- File searched: src/contrib/plugin.ts
- Line 4: PluginContext.register auto-tags provenance
- Line 80: register: (c: PluginContribution) => () => void
- Line 82: registerMany: (cs: PluginContribution[]) => () => void
- Line 126: plugin register signature is (ctx: PluginContext) => void
- Lines 218-219: scoped context wraps registry.register and registry.registerMany with track() and scope()
- No matches for statusbar or panel in the returned lines

## Concepts
- plugin registration
- PluginContext
- scoped registry
- dispose/unsubscribe pattern

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/contrib/plugin.ts`

_Importance: 3 · Confidence: 1_
