---
type: Search
title: Searched colour APIs in Affinity SDK
description: grep for setTagColour, RGBA8, and SVG11 in JS files
resource: agentmemory://observation/obs_mujvbxwo_fbf58b0ad8ab
tags: ["color management", "RGBA8", "SVG11 color keywords", "Affinity SDK", "search"]
timestamp: 2026-09-27T13:42:42.789755+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 3
confidence: 1
---
# Summary

Ran grep searches across the Affinity SDK JS files to locate colour-related APIs. Found setTagColour and setTagColourAsync in both descriptioninterface.js and document.js, plus the RGBA8 color struct constructor and the SVG11 color keywords class in colours.js.

## Facts
- setTagColour defined at descriptioninterface.js:92 and document.js:913
- setTagColourAsync defined at descriptioninterface.js:103 and document.js:1938
- RGBA8 constructor at colours.js:276: function RGBA8(r, g, b, alpha)
- SVG11 class at colours.js:360 referencing W3C SVG11 color keywords spec
- colours.js contains 1188 lines

## Concepts
- color management
- RGBA8
- SVG11 color keywords
- Affinity SDK

## Files
- `/tmp/affinity-sdk/descriptioninterface.js`
- `/tmp/affinity-sdk/document.js`
- `/tmp/affinity-sdk/colours.js`

_Importance: 3 · Confidence: 1_
