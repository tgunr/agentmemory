---
type: CommandRun
title: Inspected application.js header and nodes.js ColouredLogicalNode section
description: Ran sed in /tmp/affinity-sdk to view first 80 lines of application.js and lines 1076-1110 of nodes.js
resource: agentmemory://observation/obs_mujvamsr_cb13f56d1efc
tags: ["Affinity SDK JS bindings", "LogicalNode class hierarchy", "native API facade pattern", "commandrun"]
timestamp: 2026-09-27T13:41:41.736270+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 4
confidence: 1
---
# Summary

The agent inspected the SDK source to understand the Application wrapper classes and the ColouredLogicalNode hierarchy. The output confirms application.js provides ApplicationDocuments and ApplicationSettings facades over native APIs, while nodes.js defines coloured node types used in the document graph.

## Facts
- application.js is licensed under BSD 3-Clause, copyright Canva Pty Ltd, 2026
- application.js imports ApplicationApi, ApplicationSettingsApi, BuildKind, UiParadigm from 'affinity:application' and UiApi from 'affinity:ui'
- ApplicationDocuments class exposes static getters all, current and static method load(path) delegating to Document
- ApplicationSettings class exposes loadPSDWithEditableText and undoLimit via ApplicationSettingsApi getter/setter pairs
- nodes.js lines 1076-1110 define ColouredLogicalNode extending LogicalNode with isColouredLogicalNode=true and layerColour getter using Colour and ColouredLogicalNodeApi.getLayerColour
- ColouredLogicalNodeDefinition extends LogicalNodeDefinition with isColouredLogicalNodeDefinition=true
- DocumentNode class begins at the end of the nodes.js excerpt, extending LogicalNode

## Concepts
- Affinity SDK JS bindings
- LogicalNode class hierarchy
- native API facade pattern

## Files
- `/tmp/affinity-sdk/application.js`
- `/tmp/affinity-sdk/nodes.js`

_Importance: 4 · Confidence: 1_
