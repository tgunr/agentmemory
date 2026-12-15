---
type: FileRead
title: Inspect Node class implementation in nodes.js
description: Examining Node class properties and label-related methods
resource: agentmemory://observation/obs_mujvbhb7_e3646d885bfb
tags: ["JavaScript class inheritance", "DOM-like tree traversal", "getter and setter", "affinity-sdk", "fileread"]
timestamp: 2026-09-27T13:42:21.280322+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 3
confidence: 1
---
# Summary

The user inspected the Node class implementation in the affinity-sdk to understand its structure and how it handles properties like siblings and labels. This helps clarify the relationship between Node instances and the underlying NodeApi handles.

## Facts
- The Node class extends Selectable.
- Node provides getters for document, selfSelection, nextSibling, previousSibling, and parent.
- Sibling methods use NodeApi and createTypedNode to return new instances.
- The class includes labelGlyphAtts getter and setter for font, size, and color attributes.

## Concepts
- JavaScript class inheritance
- DOM-like tree traversal
- getter and setter
- affinity-sdk

## Files
- `/tmp/affinity-sdk/nodes.js`

_Importance: 3 · Confidence: 1_
