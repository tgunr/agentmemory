---
type: CommandRun
title: Inspect nodeFactory and node exports in nodes.js
description: Searching for node creation logic and exported node types
resource: agentmemory://observation/obs_mujvb85x_1248d7dc59a8
tags: ["factory pattern", "node instantiation", "module exports", "raster adjustment nodes", "commandrun"]
timestamp: 2026-09-27T13:42:09.426758+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 5
confidence: 1
---
# Summary

The command searched for the `nodeFactory` implementation and the subsequent exports in `nodes.js`. This reveals how nodes are instantiated and provides a comprehensive list of available node types in the affinity-sdk.

## Facts
- A `nodeFactory` instance is created at line 9600 in `nodes.js`.
- The `createTypedNode(handle)` function uses `nodeFactory.create(handle)` to instantiate nodes.
- The file contains a large number of exported node types, including ArtTextNode, DocumentNode, ImageNode, LogicalNode, and various Raster/Adjustment nodes.

## Concepts
- factory pattern
- node instantiation
- module exports
- raster adjustment nodes

## Files
- `/tmp/affinity-sdk/nodes.js`

_Importance: 5 · Confidence: 1_
