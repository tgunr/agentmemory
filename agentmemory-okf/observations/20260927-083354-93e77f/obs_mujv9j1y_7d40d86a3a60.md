---
type: CommandRun
title: Inspected Document class and rootNode usage in document.js
description: Viewed lines 195-260 and grepped rootNode/allLayers references in /tmp/affinity-sdk/document.js
resource: agentmemory://observation/obs_mujv9j1y_7d40d86a3a60
tags: ["JavaScript class lazy initialization", "document node tree traversal", "Layers collection", "Affinity SDK Node.js wrapper", "commandrun"]
timestamp: 2026-09-27T13:40:50.226908+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 4
confidence: 1
---
# Summary

Inspected document.js to understand the Document class structure and how rootNode and Layers are used. The Document class lazily caches a root DocumentNode, and Layers are built from the root node's handle. This reveals the document/layer traversal pattern in the Affinity SDK wrapper.

## Facts
- File: /tmp/affinity-sdk/document.js
- Lines 195-260 show DocumentPresetApi getter properties: marginsEnabled, bleed, useDrawingScale, drawingScale, colourProfileName, isMultiPage
- Layers class extends Collection and iterates node children via NodesModule.getNodeChildren or getNodeChildrenRecursive
- Document class extends HandleObject with private #rootNode field, lazily initialized via DocumentApi.getRootNode(this.handle) at line 273
- rootNode is referenced at lines 599, 607, 612, 617, 621, 1954, 1958; line 617 constructs new Layers(this.rootNode.handle, false, false)
- rootNode used for pageCount (line 1954) and spreadCount (line 1958)

## Concepts
- JavaScript class lazy initialization
- document node tree traversal
- Layers collection
- Affinity SDK Node.js wrapper

## Files
- `/tmp/affinity-sdk/document.js`

_Importance: 4 · Confidence: 1_
