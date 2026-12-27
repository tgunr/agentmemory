---
type: CommandRun
title: SDK named exports verification check
description: Checked useValue, Tip, cn, host exports in src/sdk/index.ts
resource: agentmemory://observation/obs_mu9mmvsu_53babde198a1
tags: ["TypeScript named exports", "SDK barrel file", "grep export verification", "commandrun"]
timestamp: 2026-09-20T09:41:34.970081+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

A terminal command verified which named exports exist in the SDK barrel file by counting export declarations and export block mentions for useValue, Tip, cn, and host. Output was redirected to /tmp/kilo_sdk_check.txt rather than displayed. The command completed successfully.

## Facts
- Command executed in ~/.hermes/hermes-agent/apps/desktop
- Checked for named exports useValue, Tip, cn, host in src/sdk/index.ts
- Results saved to /tmp/kilo_sdk_check.txt
- Exit code 0, no error

## Concepts
- TypeScript named exports
- SDK barrel file
- grep export verification

## Files
- `src/sdk/index.ts`
- `/tmp/kilo_sdk_check.txt`

_Importance: 3 · Confidence: 1_
