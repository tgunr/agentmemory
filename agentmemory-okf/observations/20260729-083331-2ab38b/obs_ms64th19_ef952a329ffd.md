---
type: CommandRun
title: Check pnpm lockfile versions and sizes
description: Inspected root and desktop pnpm-lock.yaml in hermes-agent repo
resource: agentmemory://observation/obs_ms64th19_ef952a329ffd
tags: ["pnpm-lock.yaml", "lockfileVersion 9.0", "monorepo", "依赖管理", "commandrun"]
timestamp: 2026-07-29T13:40:06.138782+00:00
source: agentmemory
session_id: 20260729_083331_2ab38b
importance: 3
confidence: 1
---
# Summary

The terminal command inspected pnpm-lock.yaml files in the hermes-agent repository root and apps/desktop subdirectory. Both lockfiles are pnpm v9 format with identical settings, but the desktop lockfile is significantly larger (423KB vs 22KB), suggesting many more dependencies in the desktop app package.

## Facts
- Root pnpm-lock.yaml at ~/.hermes/hermes-agent/pnpm-lock.yaml is 21993 bytes
- Desktop pnpm-lock.yaml at ~/.hermes/hermes-agent/apps/desktop/pnpm-lock.yaml is 423484 bytes
- Both lockfiles use lockfileVersion: '9.0' with settings autoInstallPeers: true and excludeLinksFromLockfile: false
- Both files dated Jul 25 11:51

## Concepts
- pnpm-lock.yaml
- lockfileVersion 9.0
- monorepo
- 依赖管理

## Files
- `~/.hermes/hermes-agent/pnpm-lock.yaml`
- `~/.hermes/hermes-agent/apps/desktop/pnpm-lock.yaml`

_Importance: 3 · Confidence: 1_
