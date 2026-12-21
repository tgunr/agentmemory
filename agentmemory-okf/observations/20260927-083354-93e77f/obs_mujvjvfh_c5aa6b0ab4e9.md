---
type: CommandRun
title: Inspected colour exports and tagColour property in Affinity SDK
description: Ran grep/sed on colours.js and descriptioninterface.js in /tmp/affinity-sdk
resource: agentmemory://observation/obs_mujvjvfh_c5aa6b0ab4e9
tags: ["module.exports colour types", "tagColour getter setter", "Affinity SDK colour module", "commandrun"]
timestamp: 2026-09-27T13:48:52.827316+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 3
confidence: 1
---
# Summary

Ran a terminal command to inspect the colour module exports in colours.js and locate the tagColour accessor in descriptioninterface.js. The output confirms the full set of exported colour types, the colourData convenience object, the main Colour class export, and the presence of a tagColour getter/setter pair. This is routine code exploration of the Affinity SDK colour system.

## Facts
- colours.js exports RGBA16, RGBAuf, I8, IA8, I16, IA16, CMYK8, CMYKA8, CMYKf, CMYKAf, LAB16, LABA16, HSLf, HSLAf via module.exports
- Convenience aliases: RGB = RGBA8, IA = IA8, HSL = HSLAf
- module.exports.colourData object contains CMYKA8, CMYKAf, ColourStop, HSLAf, IA16, IA8 from coloursModule
- module.exports.Colour = Colour at line 1144 in colours.js
- descriptioninterface.js defines get tagColour() at line 74 and set tagColour(colour) at line 113

## Concepts
- module.exports colour types
- tagColour getter setter
- Affinity SDK colour module

## Files
- `/tmp/affinity-sdk/colours.js`
- `/tmp/affinity-sdk/descriptioninterface.js`

_Importance: 3 · Confidence: 1_
