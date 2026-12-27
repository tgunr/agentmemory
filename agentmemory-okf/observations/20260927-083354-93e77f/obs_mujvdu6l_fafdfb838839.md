---
type: CommandRun
title: Inspect nodes.js Node class APIs
description: Checked tagColour, visibilityInterface, and NodeChildType usage in /tmp/affinity-sdk/nodes.js
resource: agentmemory://observation/obs_mujvdu6l_fafdfb838839
tags: ["Node API", "visibility interface", "NodeChildType", "commandrun"]
timestamp: 2026-09-27T13:44:11.273467+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 2
confidence: 1
---
# Summary

Ran read-only grep and sed inspections against nodes.js to locate tagColour, visibility interface, and child-type APIs. The results show tagColour is exposed through the description interface, visibility is lazily wrapped, and child traversal uses Main and Enclosure node child types.

## Facts
- nodes.js line 638 defines a tagColour getter delegating to descriptionInterface.tagColour.
- nodes.js line 647 defines a tagColour setter accepting colour.
- nodes.js lines 725-728 lazily initialize visibilityInterface via VisibilityInterfaceModule using NodeApi.getVisibilityInterface(this.handle).
- nodes.js uses NodeChildType.Main for first/last/main children at lines 475, 479, and 499.
- nodes.js uses NodeChildType.Enclosure for enclosure children at line 503.
- nodes.js also constructs NodeChildren with NodeChildType.Main and false at line 7613.

## Concepts
- Node API
- visibility interface
- NodeChildType

## Files
- `/tmp/affinity-sdk/nodes.js`

_Importance: 2 · Confidence: 1_
