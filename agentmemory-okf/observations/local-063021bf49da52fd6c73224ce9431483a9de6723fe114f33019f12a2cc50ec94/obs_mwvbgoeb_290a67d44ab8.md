---
type: Error
title: Terminal command failed with SIGTERM
description: TypeScript type checking interrupted
resource: agentmemory://observation/obs_mwvbgoeb_290a67d44ab8
tags: ["TypeScript type checking", "SIGTERM", "tsc noEmit", "error"]
timestamp: 2026-11-24T23:19:10.211289+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 3
confidence: 1
---
# Summary

The attempt to run a TypeScript type check via npx tsc was terminated by a SIGTERM signal. This indicates the process was killed externally, likely due to a timeout or a system shutdown request during the 45-second execution.

## Facts
- Command: cd ~/.hermes/hermes-agent/apps/desktop && npx tsc --noEmit -p tsconfig.json 2&gt;1 | head -30
- Exit code: -15 (SIGTERM)
- Duration: 45551 ms

## Concepts
- TypeScript type checking
- SIGTERM
- tsc noEmit

## Files
- `~/.hermes/hermes-agent/apps/desktop/tsconfig.json`

_Importance: 3 · Confidence: 1_
