---
type: CommandRun
title: Vitest suite execution failure
description: Running tests for sidebar and shell components in apps/desktop
resource: agentmemory://observation/obs_mwwjnxzm_85c23e250f4a
tags: ["Vitest", "Unit Testing", "Component Testing", "Regression", "commandrun"]
timestamp: 2026-11-25T19:56:32.338805+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 6
confidence: 1
---
# Summary

The agent ran Vitest to check the status of sidebar and shell component tests. The execution returned multiple failures across all targeted test files in the shell directory, indicating a widespread regression or environment issue.

## Facts
- Command executed: pnpm exec vitest run src/app/chat/sidebar src/app/shell
- Environment used node-26.12.1 via specific PATH injection
- All tested files in src/app/shell failed

## Concepts
- Vitest
- Unit Testing
- Component Testing
- Regression

## Files
- `apps/desktop/src/app/chat/sidebar`
- `apps/desktop/src/app/shell/approval-mode-menu.test.tsx`
- `apps/desktop/src/app/shell/context-usage-panel.test.tsx`
- `apps/desktop/src/app/shell/gateway-menu-panel.test.tsx`
- `apps/desktop/src/app/shell/model-catalog-menu.search-fold.test.tsx`
- `apps/desktop/src/app/shell/model-catalog-menu.test.tsx`
- `apps/desktop/src/app/shell/model-edit-submenu.test.tsx`
- `apps/desktop/src/app/shell/model-menu-panel.test.tsx`
- `apps/desktop/src/app/shell/statusbar-context-menu.test.tsx`
- `apps/desktop/src/app/shell/statusbar-visibility.test.tsx`
- `apps/desktop/src/app/shell/system-resources-statusbar.test.tsx`

_Importance: 6 · Confidence: 1_
