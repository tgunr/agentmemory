---
type: CommandRun
title: Probe nodes.js class hierarchy for fill and colour properties
description: Python regex scan of class bodies in Affinity SDK nodes.js
resource: agentmemory://observation/obs_mujvdprm_bd320c079f27
tags: ["Affinity SDK", "nodes.js class hierarchy", "brushFill", "fillDescriptor", "tagColour", "regex source inspection", "commandrun"]
timestamp: 2026-09-27T13:44:05.551264+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 4
confidence: 1
---
# Summary

The agent inspected the Affinity SDK nodes.js source to determine which node base classes define brushFill, tagColour, and fillDescriptor. Results show LogicalNode owns brushFill and fillDescriptor, while base Node owns tagColour, meaning fill-related APIs live on LogicalNode and colour tagging on Node.

## Facts
- Scanned class bodies in /tmp/affinity-sdk/nodes.js for RasterNode, PhysicalNode, LogicalNode, Node
- RasterNode: brushFill=False, tagColour=False, fillDescriptor=False
- PhysicalNode: brushFill=False, tagColour=False, fillDescriptor=False
- LogicalNode: brushFill=True, tagColour=False, fillDescriptor=True
- Node: brushFill=False, tagColour=True, fillDescriptor=False
- Command used a heredoc python3 script with re.search over r'class %s extends \w+ \{(.*?)\nclass ' with re.S
- Exit code 0, no errors

## Concepts
- Affinity SDK
- nodes.js class hierarchy
- brushFill
- fillDescriptor
- tagColour
- regex source inspection

## Files
- `/tmp/affinity-sdk/nodes.js`

_Importance: 4 · Confidence: 1_
