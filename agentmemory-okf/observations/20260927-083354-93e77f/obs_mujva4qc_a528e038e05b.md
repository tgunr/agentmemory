---
type: FileRead
title: Inspected VectorNodeDefinition and Colour class APIs
description: Read nodes.js around fill descriptors and grepped Colour named-colour getters in colours.js
resource: agentmemory://observation/obs_mujva4qc_a528e038e05b
tags: ["Colour", "FillDescriptor", "VectorNodeDefinition", "Affinity SDK", "fileread"]
timestamp: 2026-09-27T13:41:18.321266+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 5
confidence: 1
---
# Summary

The observation captures part of the Affinity SDK's vector node API, showing how Colour values are normalized into solid fill descriptors and which node-level fill/transparency operations are available. It also confirms the Colour class provides static named colour getters, including British/American spelling variants.

## Facts
- nodes.js lines 8509-8545 include asFillDescriptor, which converts a Colour to FillDescriptor.createSolid(x)
- VectorNodeDefinition has addBrushFillDescriptor(brushFillDescriptor), addLineDescriptors(lineFillDescriptor, lineStyleDescriptor), and transparencyDescriptor getter/setter
- Colour is defined at colours.js line 40 and extends HandleObject
- Colour exposes static named-colour getters including darkgray/darkgrey, gray/grey, lightgray/lightgrey, slategray/slategrey, and related variants

## Concepts
- Colour
- FillDescriptor
- VectorNodeDefinition
- Affinity SDK

## Files
- `nodes.js`
- `colours.js`

_Importance: 5 · Confidence: 1_
