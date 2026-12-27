---
type: task
title: Skill viewed: raster-inlay-previews
description: post_tool_call hook captured skill_view for inlay preview skill
resource: agentmemory://observation/obs_mx9cvb9v_af7cf5b6621c
tags: ["raster-inlay-previews", "connected components flood fill", "DXF validation", "linear light compositing", "task"]
timestamp: 2026-12-04T19:07:19.123884+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 4
confidence: 1
---
# Summary

The post_tool_call hook recorded a successful skill_view call for "raster-inlay-previews". The retrieved skill documents how to build approximate raster inlay previews from cached monochrome images, covering connected-component region detection, polarity conventions for black-design-on-colored-inlay, topology testing via BFS, and linear-light compositing for gold-on-black line art. It explicitly cautions that previews are visual approximations and should be validated against source DXFs rather than treated as manufacturing specifications.

## Facts
- skill_view invoked for skill "raster-inlay-previews", returned success
- Skill metadata: author Hermes Agent, version 1.0.0, license MIT, tags [canvas, preview, raster, inlay], related skill visual-design
- Skill purpose: visual-only inlay simulations from cached monochrome PNG previews at natural dimensions
- Region detection uses four-connected flood fill excluding edge-connected and tiny regions; ink labeled with 8-connectivity, BFS from exterior light for topology testing
- Guidance warns raster regions are visual guesses, not CAD topology or manufacturing specs; recommends comparing with source DXFs and user-confirmed examples
- Compositing guidance: gold-on-black strokes in linear light, not sRGB multiplication, to avoid dimming antialiased strokes

## Concepts
- raster-inlay-previews
- connected components flood fill
- DXF validation
- linear light compositing

_Importance: 4 · Confidence: 1_
