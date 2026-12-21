---
type: Search
title: Inspect Affinity SDK node classes and module exports
description: /tmp/affinity-sdk nodes.js, colours.js, document.js, commands.js
resource: agentmemory://observation/obs_mujvjrt3_bcee397c9b28
tags: ["Affinity SDK", "Node.js native bindings", "module.exports", "NodeChildType", "CompoundCommandBuilder", "DocumentCommand", "search"]
timestamp: 2026-09-27T13:48:48.132337+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 5
confidence: 1
---
# Summary

The agent inspected the Affinity SDK JavaScript bindings, viewing Node class child-access methods in nodes.js and enumerating public exports from colours.js, document.js, and commands.js. This reveals the SDK surface area for colour data, document options, and command building.

## Facts
- Working directory: /tmp/affinity-sdk
- nodes.js lines 470-505 define Node class members: firstChild, lastChild, getFirstChild(nodeChildType), getLastChild(nodeChildType), children (NodeChildType.Main), enclosures (NodeChildType.Enclosure)
- colours.js exports colourData members IA8, LABA16, M16, M8, Mf, RGBA16, RGBA8, RGBAuf at lines 1181-1188
- document.js exports NewDocumentOptions, PackageResourcesPolicy, RasterFormat, SpatialAnchor, UnitType at lines 2543-2547
- commands.js exports CompoundCommandBuilder at line 2150 and DocumentCommand at line 2151

## Concepts
- Affinity SDK
- Node.js native bindings
- module.exports
- NodeChildType
- CompoundCommandBuilder
- DocumentCommand

## Files
- `/tmp/affinity-sdk/nodes.js`
- `/tmp/affinity-sdk/colours.js`
- `/tmp/affinity-sdk/document.js`
- `/tmp/affinity-sdk/commands.js`

_Importance: 5 · Confidence: 1_
