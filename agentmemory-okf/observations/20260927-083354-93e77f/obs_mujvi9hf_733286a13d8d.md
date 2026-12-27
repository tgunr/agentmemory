---
type: FileRead
title: Read NodeChildrenOnly and NodeChildren class definitions
description: Inspected /tmp/affinity-sdk/nodes.js and document.js via terminal sed
resource: agentmemory://observation/obs_mujvi9hf_733286a13d8d
tags: ["NodeChildrenOnly", "NodeChildren", "spread nodes", "Affinity SDK", "fileread"]
timestamp: 2026-09-27T13:47:37.726934+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 3
confidence: 1
---
# Summary

Read source code from the Affinity SDK to understand the node collection hierarchy, specifically NodeChildrenOnly and NodeChildren classes. The inspection reveals how spread nodes are modeled, including spread extents, layers, artboards, and physical root interfaces. This matters for understanding document structure traversal in the SDK.

## Facts
- NodeChildrenOnly extends Collection with constructor(parentNodeHandle, childType, reversed) and a generator using getNodeChildren
- NodeChildren extends NodeChildrenOnly, overrides reverse(), has isSpreadNode getter returning true
- NodeChildren exposes layers, getSpreadExtents(options), physicalRootInterface, heightPixels, spreads, artboards, and hasArtboards getters
- NodeChildren.spreads returns NodesModule.NodeChildrenOnly(rootNode.handle, NodeChildType.Main, false)
- Command read lines 377-400 and 7605-7625 of nodes.js, and 610-630 of document.js

## Concepts
- NodeChildrenOnly
- NodeChildren
- spread nodes
- Affinity SDK

## Files
- `/tmp/affinity-sdk/nodes.js`
- `/tmp/affinity-sdk/document.js`

_Importance: 3 · Confidence: 1_
