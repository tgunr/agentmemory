---
type: CommandRun
title: List and test audio input source
description: Running terminal commands to identify audio devices
resource: agentmemory://observation/obs_mxos48ip_721cbbc8661f
tags: ["audio input switching", "SwitchAudioSource", "device testing", "commandrun"]
timestamp: 2026-12-15T14:10:42.337666+00:00
source: agentmemory
session_id: local-4e85a0d0deb86d7724a34da89e732f7c5783e046ac8926954e9c12cad4c90076
importance: 3
confidence: 1
---
# Summary

The user attempted to identify the current audio input device using SwitchAudioSource and then ran a test script at /tmp/micdev. The test script reached its timeout limit without returning a successful result.

## Facts
- Command executed: SwitchAudioSource -c -t input
- Current input source identified as: USB Camera Audio
- The command /tmp/micdev timed out with exit code 124

## Concepts
- audio input switching
- SwitchAudioSource
- device testing

## Files
- `/tmp/micdev`

_Importance: 3 · Confidence: 1_
