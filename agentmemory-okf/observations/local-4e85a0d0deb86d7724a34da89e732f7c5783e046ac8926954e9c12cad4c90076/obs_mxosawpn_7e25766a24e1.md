---
type: CommandRun
title: Switch audio input to USB Camera Audio
description: Configuring system audio device via terminal
resource: agentmemory://observation/obs_mxosawpn_7e25766a24e1
tags: ["audio device configuration", "SwitchAudioSource", "input device switching", "commandrun"]
timestamp: 2026-12-15T14:15:53.627339+00:00
source: agentmemory
session_id: local-4e85a0d0deb86d7724a34da89e732f7c5783e046ac8926954e9c12cad4c90076
importance: 4
confidence: 1
---
# Summary

The system switched the default input audio device to the USB Camera Audio. A subsequent test using micdev3 confirmed that the device is capturing frames correctly.

## Facts
- Command executed: SwitchAudioSource -t input -s "USB Camera Audio"
- Verified audio input device is "USB Camera Audio"
- Captured audio device status using /tmp/micdev3
- Exit code 0 indicates successful device switch and capture test

## Concepts
- audio device configuration
- SwitchAudioSource
- input device switching

_Importance: 4 · Confidence: 1_
