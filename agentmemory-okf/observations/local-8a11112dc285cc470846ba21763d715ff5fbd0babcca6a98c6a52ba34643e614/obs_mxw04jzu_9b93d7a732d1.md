---
type: CommandRun
title: Inspected compact controls sheet component and references
description: Ran sed and grep in ~/.hermes/hermes-agent/apps/desktop/src/app/chat/composer
resource: agentmemory://observation/obs_mxw04jzu_9b93d7a732d1
tags: ["React composer controls sheet", "TypeScript custom hook useCompactControlsSheet", "commandrun"]
timestamp: 2026-12-20T15:29:17.370374+00:00
source: agentmemory
session_id: local-8a11112dc285cc470846ba21763d715ff5fbd0babcca6a98c6a52ba34643e614
importance: 3
confidence: 1
---
# Summary

The agent inspected the composer compact controls sheet implementation and its usages across the codebase to understand component structure, state management via the useCompactControlsSheet hook, and where the sheet state is consumed.

## Facts
- Command: sed -n 590,640p app/chat/composer/compact-controls-sheet.tsx plus grep -rn \"CompactControlsSheet\" --include=*.tsx . | grep -v test | head
- Exit code 0, status ok, duration 481 ms
- compact-controls-sheet.tsx line 590-640 contains JSX rows: model selector with ModelPill, reasoning effort with ReasoningPill, workspace toggle with ComposerProjectPill, approval mode with ComposerApprovalPill, and conditional CompactSheetGitSection
- CompactControlsSheetState interface defined at line 137; useCompactControlsSheet hook at line 147
- ComposerCompactControlsSheetProps interface at line 509; ComposerCompactControlsSheet component at line 530
- Referenced in index.tsx (import line 55, hook call line 453), classic-composer-body.tsx (import line 8, state type line 17), and controls.tsx (line 21)

## Concepts
- React composer controls sheet
- TypeScript custom hook useCompactControlsSheet

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/composer/compact-controls-sheet.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/composer/index.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/composer/portal/classic-composer-body.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/composer/controls.tsx`

_Importance: 3 · Confidence: 1_
