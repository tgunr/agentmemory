---
type: CommandRun
title: macOS memory and swap usage check
description: Terminal diagnostic reporting free RAM and swap usage
resource: agentmemory://observation/obs_mtbeu7du_103b8c0f27dd
tags: ["macOS memory pressure", "vm_stat", "swap usage", "commandrun"]
timestamp: 2026-08-27T10:59:09.662826+00:00
source: agentmemory
session_id: 20260827_055322_afac71
importance: 4
confidence: 1
---
# Summary

The agent ran a terminal command on macOS to check current free memory and swap usage. Results show only 1.23 GB free plus speculative memory and high swap usage, with 15214.69M of 16384M used. This indicates significant memory pressure and is useful for diagnosing performance or resource constraints.

## Facts
- free+speculative memory: 1.23 GB
- purgeable memory: 0.08 GB
- swap total 16384.00M, used 15214.69M, free 1169.31M, encrypted
- command exited with code 0

## Concepts
- macOS memory pressure
- vm_stat
- swap usage

_Importance: 4 · Confidence: 1_
