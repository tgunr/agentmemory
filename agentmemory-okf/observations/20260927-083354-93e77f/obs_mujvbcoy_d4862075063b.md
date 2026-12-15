---
type: CommandRun
title: Locate and inspect NodeFactory class
description: Searching for node instantiation logic in affinity-sdk
resource: agentmemory://observation/obs_mujvbcoy_d4862075063b
tags: ["Factory Pattern", "Node instantiation", "Handler pattern", "JavaScript private class fields", "commandrun"]
timestamp: 2026-09-27T13:42:15.296353+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 6
confidence: 1
---
# Summary

The command searched for the NodeFactory class definition to understand how different node types are instantiated. The output reveals a factory pattern where a NodeCast object dispatches creation to specific handlers that push new node instances into an internal array.

## Facts
- NodeFactory is located in /tmp/affinity-sdk/nodes.js at line 9506
- The class uses a NodeCast instance (#caster) to handle node creation via specialized handlers
- Handlers map specific node types (e.g., ArtTextNode, AdjustmentRasterNode, GaussianBlurFilterRasterNode) to their corresponding class constructors
- Nodes are stored in a private #nodes array

## Concepts
- Factory Pattern
- Node instantiation
- Handler pattern
- JavaScript private class fields

## Files
- `/tmp/affinity-sdk/nodes.js`

_Importance: 6 · Confidence: 1_
