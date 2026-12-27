---
type: discovery
title: macos-memory-optimization skill details
description: Viewed skill for quitting idle GUI apps over SSH to free RAM on a Mac backend
resource: agentmemory://observation/obs_mta4v05j_646e2fe31f77
tags: ["macos memory optimization", "osascript", "vm_stat parsing", "launchctl gateway guard", "macosメモリ最適化", "discovery"]
timestamp: 2026-08-26T13:32:04.611730+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 5
confidence: 1
---
# Summary

Viewed the macos-memory-optimization skill, which documents a validated technique for reclaiming RAM on a headless Mac backend via SSH using osascript to list and quit GUI apps while protecting Hermes and Finder. It includes critical warnings about vm_stat trailing-dot parsing and a hard gateway guard blocking launchctl, meaning Ollama (run under net.polymicro.ollama launchd job) cannot be stopped from Hermes and requires a separate shell on the Mac.

## Facts
- Skill name: macos-memory-optimization; description: Quit idle GUI apps over SSH to free RAM on a Mac backend.
- Core technique uses osascript over SSH from Hermes backend: `osascript -e 'tell application "System Events" to get name of (processes whose background only is false)'`
- Gracefully quit all GUI apps except protected set (minimum: Hermes and Finder); escalate to kill by PID then kill -9 after ~8s if quit ignored.
- vm_stat parsing gotcha: values carry trailing dot (e.g. `525030.`); strip with `${var%.*}` before bash arithmetic; compute avail = (free+inactive+purgeable) * pagesize.
- CRITICAL PITFALL: launchctl bootout/unload/load/bootstrap is blocked by Hermes gateway static content guard, even in dead branches; 3 blocked runs observed in one session.
- Ollama GUI app runs under launchd job `net.polymicro.ollama` (KeepAlive=true) owning multi-GB llama-server; freeing it requires blocked launchctl, must be done from separate shell outside gateway.
- Host guard: refuse destructive remote scripts unless `hostname` matches intended target (e.g. `*mini*`).
- Referenced files: references/launchctl-guard-and-ollama.md, scripts/suspend-mini.sh

## Concepts
- macos memory optimization
- osascript
- vm_stat parsing
- launchctl gateway guard
- macosメモリ最適化

## Files
- `references/launchctl-guard-and-ollama.md`
- `scripts/suspend-mini.sh`

_Importance: 5 · Confidence: 1_
