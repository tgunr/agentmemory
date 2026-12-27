---
type: CommandRun
title: freefall CLI dry-run: open new tab in Safari
description: Ran freefall 0.3.0 in dry-run mode with kilo provider and local decider
resource: agentmemory://observation/obs_mxw13xwy_0f6b0764be63
tags: ["CLI automation", "computer-use agent", "dry-run testing", "macOS automation", "freefall", "commandrun"]
timestamp: 2026-12-20T15:56:48.370404+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A dry-run test of the freefall computer-use agent attempted to open a new tab in Safari using the kilo:kilo-auto/efficient provider with local decision gating. All 6 planned commands were generated and risk-scored but not injected, completing in 1 turn before hitting the max_turns limit. Performance metrics and a JSONL log were recorded for analysis.

## Facts
- Command executed: freefall.cli run --provider kilo:kilo-auto/efficient --decider local --text "open a new tab in Safari" --dry-run --max-turns 1
- Status: ok, exit code 0, duration 5489ms, no errors
- Mode: dry-run (nothing is injected), session 20261220-095643-1685ee
- 6 commands executed in 1 turn before max_turns limit
- Command sequence: cmd+space, type "Safari", wait 800ms, press return, wait 1500ms, press cmd+t
- Screen capture: 15 grabs, 3 kept by change gate, last grab 34.3ms, encode 1.1ms
- Log written to: runs/20261220-095643-1685ee.jsonl

## Concepts
- CLI automation
- computer-use agent
- dry-run testing
- macOS automation
- freefall

## Files
- `runs/20261220-095643-1685ee.jsonl`

_Importance: 5 · Confidence: 1_
