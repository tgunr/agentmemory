---
type: CommandRun
title: Run material catalog test script
description: Executing cost/test_catalog.py to verify material and size data
resource: agentmemory://observation/obs_mxnq7zav_5a1df8b46097
tags: ["material catalog", "cost estimation", "CNC sizing", "laser compatibility", "commandrun"]
timestamp: 2026-12-14T20:29:51.607910+00:00
source: agentmemory
session_id: local-b703780fc520eb26fb439fbc4f4a63ad4af592788ff381a6c600937dce6e382b
importance: 4
confidence: 1
---
# Summary

The user ran a test script to inspect the contents of the material and size catalog. The output confirms the available material SKUs, their costs, processing capabilities (laser, cnc, uv), and dimension-to-machine mappings.

## Facts
- Materials include MDF, Baltic Birch, Basswood, Hard Maple, and Black Walnut.
- Material pricing is provided in $/sqft.
- Laser-compatible materials are explicitly identified.
- Sizes range from 10x12 to 48x96, categorized by machine compatibility (xtool-p3, onefinity-foreman).

## Concepts
- material catalog
- cost estimation
- CNC sizing
- laser compatibility

## Files
- `cost/test_catalog.py`

_Importance: 4 · Confidence: 1_
