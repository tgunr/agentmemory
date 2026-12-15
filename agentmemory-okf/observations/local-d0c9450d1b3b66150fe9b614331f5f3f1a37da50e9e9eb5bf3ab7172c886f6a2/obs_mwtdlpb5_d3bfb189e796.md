---
type: discovery
title: Inspect hermes integration status
description: Comparing local hermes integration with upstream changes
resource: agentmemory://observation/obs_mwtdlpb5_d3bfb189e796
tags: ["MCP server", "native provider", "git diff", "plugin integration", "hermes integration", "discovery"]
timestamp: 2026-11-23T14:43:31.548711+00:00
source: agentmemory
session_id: local-d0c9450d1b3b66150fe9b614331f5f3f1a37da50e9e9eb5bf3ab7172c886f6a2
importance: 4
confidence: 1
---
# Summary

The user investigated the current state of the hermes integration by comparing the local version against the upstream main branch. The diff reveals a major documentation overhaul and changes in how the integration is described, specifically highlighting a native provider that requires Hermes 0.21.6+.

## Facts
- The local directory contains integrations: filesystem-watcher, hermes, openclaw, and pi.
- Upstream changes in integrations/hermes include the addition of .npmignore.
- README.md has undergone significant restructuring, moving from an MCP-focused setup to a "native provider" description.
- The native provider adds automatic recall, conversation capture, and three memory tools.
- The provider requires Hermes 0.21.6 or later.

## Concepts
- MCP server
- native provider
- git diff
- plugin integration
- hermes integration

## Files
- `integrations/hermes/.npmignore`
- `integrations/hermes/README.md`

_Importance: 4 · Confidence: 1_
