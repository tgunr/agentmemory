---
type: CommandRun
title: Searched for getGlobalModelInfo references in Hermes desktop app
description: Terminal grep in ~/.hermes/hermes-agent/apps/desktop
resource: agentmemory://observation/obs_mxm9p6xu_d30c091151dc
tags: ["TypeScript unit testing", "vi.fn mocking", "Hermes desktop app", "commandrun"]
timestamp: 2026-12-13T19:59:35.010357+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 3
confidence: 1
---
# Summary

A terminal grep command searched the Hermes desktop app source tree for references to getGlobalModelInfo, excluding api/models.ts. The search identified mock implementations using vi.fn() in two test files under src/app/settings/, showing how the function is stubbed in unit tests with various provider and model return values.

## Facts
- Command: grep -rn "getGlobalModelInfo" src/ --include=*.ts --include=*.tsx | grep -v "api/models.ts | head
- Exit code: 0, duration: 1048ms, status: ok
- Found mock usage in src/app/settings/unified-models-page.test.tsx line 49 returning model 'google/gemini-4-neon' provider 'nous'
- Found mock definition and usage in src/app/settings/model-settings.test.tsx lines 24, 46, 76, 132, 141, 210, 231, 245, 268
- Mock return values include provider/model pairs like 'nous'/'hermes-4', 'retired-provider'/'', 'anthropic'/'

## Concepts
- TypeScript unit testing
- vi.fn mocking
- Hermes desktop app

## Files
- `src/app/settings/unified-models-page.test.tsx`
- `src/app/settings/model-settings.test.tsx`

_Importance: 3 · Confidence: 1_
