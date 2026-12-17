---
type: discovery
title: Inspect Fill Descriptor and Colour Implementations
description: Examining document.js, fills.js, and colours.js in affinity-sdk
resource: agentmemory://observation/obs_mujvcgg3_86c18d3cc68e
tags: ["fill descriptor", "command pattern", "RGBA8", "document command", "discovery"]
timestamp: 2026-09-27T13:43:06.816064+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 5
confidence: 1
---
# Summary

The inspection reveals how fill descriptors are constructed and passed to document commands. It also clarifies the utility functions used to create colour objects within the SDK.

## Facts
- document.js uses makeFillDescriptor to wrap fill/color data for CommandsModule.DocumentCommand methods.
- fills.js exports makeFillDescriptor and various Fill types (BitmapFill, GradientFill, etc.).
- colours.js provides helper functions like RGB8, RGBA8, RGB16, and RGBA16 which wrap Colour.createRGBA/16.
- RGBA8 implementation defaults alpha to 255 if not provided.

## Concepts
- fill descriptor
- command pattern
- RGBA8
- document command

## Files
- `/tmp/affinity-sdk/document.js`
- `/tmp/affinity-sdk/fills.js`
- `/tmp/affinity-sdk/colours.js`

_Importance: 5 · Confidence: 1_
