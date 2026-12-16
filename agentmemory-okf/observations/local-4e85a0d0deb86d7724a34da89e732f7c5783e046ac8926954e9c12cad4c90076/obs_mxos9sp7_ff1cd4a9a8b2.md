---
type: CommandRun
title: System Audio Process Audit
description: Investigating audio device usage and potential conflicts
resource: agentmemory://observation/obs_mxos9sp7_ff1cd4a9a8b2
tags: ["audio device management", "process monitoring", "macOS Core Audio", "resource contention", "commandrun"]
timestamp: 2026-12-15T14:15:01.771978+00:00
source: agentmemory
session_id: local-4e85a0d0deb86d7724a34da89e732f7c5783e046ac8926954e9c12cad4c90076
importance: 4
confidence: 1
---
# Summary

The user executed a series of diagnostic commands to identify which processes are holding audio device handles and to check the status of coreaudiod. The output reveals significant audio activity from Wispr Flow and Reincubate Camo, which may be relevant to debugging audio capture or device conflicts.

## Facts
- coreaudiod (PID 375) is active with 7.7% CPU usage.
- Wispr Flow is heavily utilizing audio resources via multiple processes (PIDs 2149, 2423, 3071, 3072, 3348, 3350).
- ReincubateCamoAudio.driver is identified as an active audio driver (PID 401).
- Command attempted to kill process 97666 and inspect micdev3/coreaudiod/audio users.

## Concepts
- audio device management
- process monitoring
- macOS Core Audio
- resource contention

## Files
- `/Applications/Wispr Flow.app`

_Importance: 4 · Confidence: 1_
