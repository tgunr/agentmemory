---
type: Error
title: Skill creation failed: gcode-stacked-prints exists
description: Attempted to create a new skill via skill_manage
resource: agentmemory://observation/obs_mupiuaal_3482b5840680
tags: ["skill management", "gcode manipulation", "stacked-print gap separator", "error"]
timestamp: 2026-10-01T12:39:40.698457+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 3
confidence: 1
---
# Summary

An attempt was made to create a new skill named 'gcode-stacked-prints' which contains documentation and instructions for a G-code gap-filling tool. The operation failed because a skill with that exact name already exists on the filesystem.

## Facts
- The operation to create the 'gcode-stacked-prints' skill failed.
- The directory /Users/davec/.hermes/skills/gcode-stacked-prints already exists and is not empty.
- The batch operation was aborted and rolled back.

## Concepts
- skill management
- gcode manipulation
- stacked-print gap separator

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints`

_Importance: 3 · Confidence: 1_
