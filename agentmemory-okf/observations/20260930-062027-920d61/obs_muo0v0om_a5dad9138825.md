---
type: CommandRun
title: Start Hermes Desktop Background Process
description: Running hermes desktop with environment cleanup
resource: agentmemory://observation/obs_muo0v0om_a5dad9138825
tags: ["background process", "environment variable isolation", "hermes desktop", "commandrun"]
timestamp: 2026-09-30T11:28:35.635350+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 4
confidence: 1
---
# Summary

The hermes desktop application was launched as a background process. NODE_OPTIONS was unset to prevent potential conflicts with existing Node.js configurations during the launch.

## Facts
- Command: cd ~ && env -u NODE_OPTIONS hermes desktop --skip-build
- Process started in background with PID 6021
- NODE_OPTIONS environment variable was explicitly unset for this execution
- The --skip-build flag was used to expedite startup

## Concepts
- background process
- environment variable isolation
- hermes desktop

_Importance: 4 · Confidence: 1_
