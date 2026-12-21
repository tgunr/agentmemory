---
type: Search
title: Locate desktop bootstrap code and release build in hermes-agent
description: Investigating how the Hermes desktop app launches the webui
resource: agentmemory://observation/obs_msg50uze_0a8edbddacbd
tags: ["Electron bootstrap", "desktop app launch flow", "TypeScript Electron main process", "webui 启动方式", "bootstrap runner", "macOS app bundle", "search"]
timestamp: 2026-08-05T13:43:32.553430+00:00
source: agentmemory
session_id: 20260805_083703_22c4bd
importance: 4
confidence: 1
---
# Summary

A terminal search mapped the desktop app's bootstrap/startup architecture in the hermes-agent repo, showing the launch logic lives in TypeScript Electron modules under apps/desktop/electron rather than Python. It also confirmed a built macOS arm64 Hermes.app bundle exists, which is the artifact under investigation for how the webui is launched.

## Facts
- No bootstrap*.py files found under ~/.hermes/hermes-agent at maxdepth 3 — bootstrap logic is TypeScript, not Python
- Desktop Electron bootstrap modules found: apps/desktop/electron/bootstrap-runner.ts, bootstrap-platform.ts, bootstrap-repair-guard.ts, ssh-bootstrap-coordinator.ts (each with .test.ts files)
- Desktop release build exists at ~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app (created Aug 4 14:15)
- Release directory contains only mac-arm64/Hermes.app; no other platform dirs
- Command exited with code 0, no errors

## Concepts
- Electron bootstrap
- desktop app launch flow
- TypeScript Electron main process
- webui 启动方式
- bootstrap runner
- macOS app bundle

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/bootstrap-runner.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/bootstrap-platform.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/bootstrap-repair-guard.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/ssh-bootstrap-coordinator.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app`

_Importance: 4 · Confidence: 1_
