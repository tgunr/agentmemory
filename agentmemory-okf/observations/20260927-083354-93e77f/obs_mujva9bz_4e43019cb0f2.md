---
type: FileRead
title: Inspected Colour class implementation in colours.js
description: Read lines 40-140 of /tmp/affinity-sdk/colours.js
resource: agentmemory://observation/obs_mujva9bz_4e43019cb0f2
tags: ["Colour class", "ColourApi", "HandleObject wrapper pattern", "colour space formats (RGBA, CMYKA, LABA, HSLA, IA)", "fileread"]
timestamp: 2026-09-27T13:41:24.279456+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 3
confidence: 1
---
# Summary

Read the Colour class source to understand its API surface. The class delegates all colour space creation and data retrieval to ColourApi, supporting RGBA, IA, CMYKA, LABA, and HSLA formats at 8/16/float bit depths, with alpha and intensity properties exposed on instances.

## Facts
- Colour class extends HandleObject and wraps a native handle via ColourApi
- Static factory methods: createRGBA8, createRGBA16, createRGBAuf, createIA8, createIA16, createCMYKA8, createCMYKAf, createLABA16, createHSLAf, createDefault
- Instance methods include clone() and getters for RGBA8/16/uf, IA8/16, CMYKA8/f, HSLAf, each accepting applyTint and optional colourProfileSet
- Alpha property has getter/setter; intensity is read-only
- Class exposes Symbol.toStringTag ('Colour') and isColour flag for type identification

## Concepts
- Colour class
- ColourApi
- HandleObject wrapper pattern
- colour space formats (RGBA, CMYKA, LABA, HSLA, IA)

## Files
- `/tmp/affinity-sdk/colours.js`

_Importance: 3 · Confidence: 1_
