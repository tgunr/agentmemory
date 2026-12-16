---
type: CommandRun
title: Restart coreaudiod and verify audio input device
description: Troubleshooting audio input capture issues
resource: agentmemory://observation/obs_mxosaqyi_6e5b66e391dd
tags: ["coreaudiod", "audio input device", "SwitchAudioSource", "audio capture test", "commandrun"]
timestamp: 2026-12-15T14:15:46.170260+00:00
source: agentmemory
session_id: local-4e85a0d0deb86d7724a34da89e732f7c5783e046ac8926954e9c12cad4c90076
importance: 5
confidence: 1
---
# Summary

The system restarted the macOS core audio daemon to resolve potential audio issues. Following the restart, the default input device was confirmed as 'UC02' and a microphone capture test passed successfully.

## Facts
- Restarted coreaudiod process using sudo killall
- Switched audio source settings using SwitchAudioSource
- Default input device identified as UC02
- Audio capture test with /tmp/micdev3 completed successfully (exit=0)
- Capture test recorded 144000 frames with 0.0 peak

## Concepts
- coreaudiod
- audio input device
- SwitchAudioSource
- audio capture test

## Files
- `/tmp/micdev3`

_Importance: 5 · Confidence: 1_
