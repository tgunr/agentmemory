---
type: Search
title: Web search for Onefinity CNC Y axis errors
description: Investigating Y axis limit and home position errors on Redline models
resource: agentmemory://observation/obs_mtvgpk6b_fac6f7911fba
tags: ["CNC homing error", "stepper motor error", "soft limit error", "Onefinity Redline", "search"]
timestamp: 2026-09-10T11:46:55.707828+00:00
source: agentmemory
session_id: 20260910_064626_18f387
importance: 3
confidence: 1
---
# Summary

The search was performed to diagnose Y axis limit and homing errors specific to the Onefinity Redline CNC. Results indicate common issues including stepper motor errors during homing, soft limit violations, and unexpected position resets.

## Facts
- Redline Elite models may experience stepper motor errors immediately after Y axis homing.
- Homing failures can result in Y machine position drifting significantly (e.g., from -2.88 to -61.088).
- Users report Y axis position errors where the value is less than the minimum soft limit.
- Y axis hitting limits mid-cut can cause the machine to reset the Y home position unexpectedly.

## Concepts
- CNC homing error
- stepper motor error
- soft limit error
- Onefinity Redline

_Importance: 3 · Confidence: 1_
