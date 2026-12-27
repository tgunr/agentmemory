---
type: Search
title: Grep for discriminated union kind checks in desktop app
description: Searched apps/desktop/src and electron/main.ts for kind === patterns excluding tests
resource: agentmemory://observation/obs_mxuavfhu_66f212dc3c64
tags: ["TypeScript discriminated unions", "kind field type narrowing", "Electron main process", "search"]
timestamp: 2026-12-19T10:54:35.058287+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 5
confidence: 1
---
# Summary

A terminal grep command searched the Hermes desktop codebase for TypeScript discriminated union kind checks across source files and the Electron main process. The results reveal extensive use of kind fields for type narrowing across chat components, model picking, workspace scope, profile requests, and backend/bootstrap logic in electron/main.ts. This matters because it maps the core domain discriminated unions used throughout the desktop application.

## Facts
- Terminal command ran for 187ms with status ok and no error
- Searched *.ts and *.tsx files in apps/desktop/src plus apps/desktop/electron/main.ts
- Found kind checks for: resize, local, url, audio, video, file, add, remove, context, blocked, route, usage_window, multiplier, free, bootstrap-needed, token, cloud, remote, ssh, timeout
- Key files with kind checks: perf-live.ts, profile-request.ts, shiki-highlighter.tsx, media-attachment.tsx, preview-attachment.tsx, diff-lines.tsx, workspace-scope.ts, model-picker.tsx, electron/main.ts
- electron/main.ts uses backend.kind === 'bootstrap-needed', source.kind === 'ssh'/'local'/'cloud', route.kind === 'ssh', entry.kind === 'remote'/'cloud'/'ssh', probeAuth.kind === 'token'

## Concepts
- TypeScript discriminated unions
- kind field type narrowing
- Electron main process

## Files
- `apps/desktop/src/debug/perf-live.ts`
- `apps/desktop/src/sdk/profile-request.ts`
- `apps/desktop/src/components/chat/shiki-highlighter.tsx`
- `apps/desktop/src/components/chat/media-attachment.tsx`
- `apps/desktop/src/components/chat/preview-attachment.tsx`
- `apps/desktop/src/components/chat/diff-lines.tsx`
- `apps/desktop/src/components/pane-shell/workspace-scope.ts`
- `apps/desktop/src/components/model-picker.tsx`
- `apps/desktop/electron/main.ts`

_Importance: 5 · Confidence: 1_
