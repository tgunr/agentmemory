---
type: CommandRun
title: Inspect spillover cache content
description: Analyzing JSON data in Hermes cache
resource: agentmemory://observation/obs_mxg75ab5_8fb24cad9c16
tags: ["JSON parsing", "PlanAction schema", "cache inspection", "commandrun"]
timestamp: 2026-12-09T14:01:29.969583+00:00
source: agentmemory
session_id: local-35e4da960e0a3d8c9e3d9289a4badb86946493f309283e84600df9a0c7854cb8
importance: 3
confidence: 1
---
# Summary

Ran a python command to parse and sample a JSON spillover cache file. This was done to understand the schema and volume of the data stored in the Hermes cache.

## Facts
- The cache file contains 1228 JSON objects.
- Data contains 'PlanAction' objects with 'scheduledTime' and 'actionStatus' fields.
- Objects include details like 'description', 'name', and references to cloud.polymicro.net cards.
- Date ranges in sample data span from 2024 to 2555.

## Concepts
- JSON parsing
- PlanAction schema
- cache inspection

## Files
- `/Users/davec/.hermes/cache/spillover/call_c60f6f81eb66.txt`

_Importance: 3 · Confidence: 1_
