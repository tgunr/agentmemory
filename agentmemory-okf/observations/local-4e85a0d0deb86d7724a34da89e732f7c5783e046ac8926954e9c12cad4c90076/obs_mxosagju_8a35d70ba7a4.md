---
type: CommandRun
title: Restart coreaudiod and verify audio input
description: Troubleshooting audio device capture via terminal
resource: agentmemory://observation/obs_mxosagju_8a35d70ba7a4
tags: ["macOS audio subsystem", "coreaudiod", "audio device capture", "SwitchAudioSource", "commandrun"]
timestamp: 2026-12-15T14:15:32.682510+00:00
source: agentmemory
session_id: local-4e85a0d0deb86d7724a34da89e732f7c5783e046ac8926954e9c12cad4c90076
importance: 5
confidence: 1
---
# Summary

The system attempted to resolve audio issues by killing the coreaudiod process and verifying the default input source. The audio capture test confirmed that the device 'UC02' is functional and able to capture frames.

## Facts
- Attempted to restart coreaudiod using killall
- New coreaudiod process PID is 375
- Default input device after restart is UC02
- Audio capture test via /tmp/micdev3 completed successfully with exit code 0

## Concepts
- macOS audio subsystem
- coreaudiod
- audio device capture
- SwitchAudioSource

_Importance: 5 · Confidence: 1_
