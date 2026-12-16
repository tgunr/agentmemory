---
type: Search
title: Web search for Onefinity CNC Y axis soft limit error
description: Troubleshooting "Y axis position ... is less than minimum soft limit 0mm"
resource: agentmemory://observation/obs_mtvgqs32_1977b986de24
tags: ["CNC soft limits", "G-code error", "Onefinity CNC troubleshooting", "Y axis motion error", "search"]
timestamp: 2026-09-10T11:47:52.615810+00:00
source: agentmemory
session_id: 20260910_064626_18f387
importance: 3
confidence: 1
---
# Summary

The search was conducted to identify causes and solutions for a specific Onefinity CNC Y-axis soft limit error. Results indicate this is a recurring issue related to G-code execution, probing, and wasteboard surfacing where the requested coordinate falls below the 0mm minimum.

## Facts
- The error "Y axis position [value] is less than minimum soft limit 0mm" is a common issue on Onefinity CNC machines (Redline, Journeyman, Pro, etc.).
- Common triggers include running G-code with negative Y coordinates, surfacing wasteboards, or issues during probing.
- Users encounter this when the machine's software-defined safety limits prevent the toolhead from moving to a requested position.

## Concepts
- CNC soft limits
- G-code error
- Onefinity CNC troubleshooting
- Y axis motion error

_Importance: 3 · Confidence: 1_
