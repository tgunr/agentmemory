---
type: FileRead
title: Read hermes-open-target.ts deep-link resolver
description: Shared resolver for in-app navigation targets compatible with hermes:// deep links
resource: agentmemory://observation/obs_mxuaoemg_e9aab942a8ef
tags: ["deep link resolver", "hash router navigation", "plugin routing", "path safety validation", "fileread"]
timestamp: 2026-12-19T10:49:07.336262+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 4
confidence: 1
---
# Summary

Read the shared deep-link resolver used by notification activation, deep-link delivery, and plugin activate payloads. It normalizes hermes:// URLs and hash-router paths into safe in-app navigation targets, with reserved host kinds and path safety checks to prevent traversal and scheme smuggling.

## Facts
- File: /home/davec/.hermes/hermes-agent/apps/desktop/src/lib/hermes-open-target.ts
- Exports HermesOpenTarget type: string | { href: string } | { path: string; params?: Record<string, string> }
- RESERVED_DEEP_LINK_KINDS: blueprint, chat, install, mcp, open, plugin, plugin-agent, plugin-desktop, settings
- isSafeAppPath rejects paths not starting with /, starting with //, or containing .., backslash, or colon
- isPluginDeepLinkHost validates host against /^[a-z0-9][a-z0-9-]*$/ and excludes reserved kinds
- normalizeHermesOpenString handles hermes://open/<path> → /<path> and hermes://<plugin-host>/<rest> → /<plugin-host>/<rest>
- Content truncated after line 114

## Concepts
- deep link resolver
- hash router navigation
- plugin routing
- path safety validation

## Files
- `/home/davec/.hermes/hermes-agent/apps/desktop/src/lib/hermes-open-target.ts`

_Importance: 4 · Confidence: 1_
