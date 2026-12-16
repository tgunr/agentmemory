---
type: CommandRun
title: Execute micdev and inspect USB cameras
description: Running hardware diagnostics via terminal
resource: agentmemory://observation/obs_mxos6ubi_a18ab90a3d13
tags: ["USB device enumeration", "UVC Camera", "system_profiler", "device timeout", "commandrun"]
timestamp: 2026-12-15T14:12:43.902516+00:00
source: agentmemory
session_id: local-4e85a0d0deb86d7724a34da89e732f7c5783e046ac8926954e9c12cad4c90076
importance: 4
confidence: 1
---
# Summary

The agent attempted to run a device test script /tmp/micdev, which timed out after 30 seconds. To assist in debugging, the agent also ran system_profiler to list available camera hardware attached via USB/system.

## Facts
- Command "timeout 30 /tmp/micdev" exited with code 124 (timed out).
- Detected USB Camera: Model ID UVC Camera VendorID_13363 ProductID_37646.
- Detected Camo Camera, OBS Virtual Camera, and iPhone 16 Camera.

## Concepts
- USB device enumeration
- UVC Camera
- system_profiler
- device timeout

## Files
- `/tmp/micdev`

_Importance: 4 · Confidence: 1_
