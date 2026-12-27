---
type: CommandRun
title: Explored node class hierarchy in Affinity SDK nodes.js
description: Ran sed and grep to inspect brush fill methods and class definitions
resource: agentmemory://observation/obs_mujv9sry_2ddabbe60bca
tags: ["JavaScript class inheritance hierarchy", "Affinity SDK node types", "getter/setter property pattern", "commandrun"]
timestamp: 2026-09-27T13:41:02.825086+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 4
confidence: 1
---
# Summary

Inspected nodes.js in the Affinity SDK to understand the node class hierarchy. The output revealed brush fill descriptor accessor methods around lines 895-915 and a class list showing LogicalNode and PhysicalNode as major branches extending Node, with document, group, container, develop, raster, and adjustment node types defined throughout the file.

## Facts
- Command ran in /tmp/affinity-sdk against nodes.js
- Lines 895-915 show brush fill interface methods: getBrushFillDescriptor, setBrushFillDescriptor, brushFillDescriptor getter/setter, hasBrushFill
- class LogicalNode extends Node at line 869; subclasses include DocumentNode (1110), GroupNode (1133), ContainerNode (1163)
- class PhysicalNode extends Node at line 1201; subclasses include DevelopNode (1914), RasterNode (2148)
- Many adjustment raster node subclasses exist under AdjustmentRasterNode (e.g., BlackAndWhiteAdjustmentRasterNode at 2425)
- Node class hierarchy groups into NodeChildrenOnly/NodeChildren/NodeDescendents (lines 377-424)

## Concepts
- JavaScript class inheritance hierarchy
- Affinity SDK node types
- getter/setter property pattern

## Files
- `/tmp/affinity-sdk/nodes.js`

_Importance: 4 · Confidence: 1_
