---
type: CommandRun
title: Inspected Affinity colours.js constructors and imports
description: Examined Colour static factory methods and module requires in /tmp/affinity-sdk/colours.js
resource: agentmemory://observation/obs_mujvhfy2_0f035496da1f
tags: ["Affinity SDK", "Colour constructor factories", "RGBA8", "module dependencies", "handle objects", "optional colour profile set", "commandrun"]
timestamp: 2026-09-27T13:46:59.447551+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 2
confidence: 1
---
# Summary

The command inspected the Colour class in the Affinity SDK's colours.js file to understand its constructor and API usage. This reveals available colour pixel formats and the module dependencies used by the file.

## Facts
- The inspected file defines Colour static factories createRGBA8, createRGBA16, createRGBAuf, createIA8, createIA16, createCMYKA8, createCMYKAf, createLABA16, createHSLAf, and createDefault.
- Factory methods wrap results from ColourApi in a new Colour object; clone also wraps ColourApi.clone(this.handle).
- getRGBA8 accepts applyTint and optional colourProfileSet, passing colourProfileSet?.handle to ColourApi.getRGBA8.
- colours.js requires affinity:colours, affinity:common for EnumerationResult, affinity:raster for RasterFormat and RasterIntent, and /handleobject.js for HandleObject.

## Concepts
- Affinity SDK
- Colour constructor factories
- RGBA8
- module dependencies
- handle objects
- optional colour profile set

## Files
- `/tmp/affinity-sdk/colours.js`

_Importance: 2 · Confidence: 1_
