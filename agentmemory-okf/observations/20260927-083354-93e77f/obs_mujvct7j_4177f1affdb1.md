---
type: CommandRun
title: Inspect Affinity SDK Node implementation
description: Analyzing selection handling, description interfaces, and node hierarchy
resource: agentmemory://observation/obs_mujvct7j_4177f1affdb1
tags: ["selection normalization", "lazy initialization", "node hierarchy", "Affinity SDK", "commandrun"]
timestamp: 2026-09-27T13:43:23.356030+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 5
confidence: 1
---
# Summary

The command inspects the internal implementation of the Affinity SDK to understand how document selections are normalized and how nodes expose description interfaces. This provides context for how node manipulations and metadata retrieval are handled within the SDK.

## Facts
- #ensureSelection(selection) ensures a valid selection object is returned, converting raw input to a Selection via SelectionsModule.Selection.create if necessary.
- The descriptionInterface getter lazy-initializes a DescriptionInterface using NodeApi.getDescriptionInterface(this.handle).
- GroupNode and SpreadNode classes are identified in nodes.js.
- UnsharpMaskFilter-related classes exist, but direct Mask/Artboard class definitions were not explicitly matched in the grep scope provided.

## Concepts
- selection normalization
- lazy initialization
- node hierarchy
- Affinity SDK

## Files
- `/tmp/affinity-sdk/document.js`
- `/tmp/affinity-sdk/nodes.js`

_Importance: 5 · Confidence: 1_
