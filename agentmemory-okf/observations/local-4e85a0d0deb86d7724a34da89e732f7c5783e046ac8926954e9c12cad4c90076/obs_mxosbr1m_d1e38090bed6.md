---
type: CommandRun
title: Test audio input switching
description: Executing SwitchAudioSource commands via terminal
resource: agentmemory://observation/obs_mxosbr1m_d1e38090bed6
tags: ["audio input switching", "SwitchAudioSource", "shell scripting", "commandrun"]
timestamp: 2026-12-15T14:16:32.938176+00:00
source: agentmemory
session_id: local-4e85a0d0deb86d7724a34da89e732f7c5783e046ac8926954e9c12cad4c90076
importance: 3
confidence: 1
---
# Summary

The user ran a shell command sequence to test audio input switching using SwitchAudioSource. The output confirms that "USB Camera Audio" was the active source both before and after the delayed execution segments.

## Facts
- Command used SwitchAudioSource to toggle input sources.
- The selected input source was "USB Camera Audio".
- The sequence included sleeps of 5s and 20s to verify state changes over time.

## Concepts
- audio input switching
- SwitchAudioSource
- shell scripting

_Importance: 3 · Confidence: 1_
