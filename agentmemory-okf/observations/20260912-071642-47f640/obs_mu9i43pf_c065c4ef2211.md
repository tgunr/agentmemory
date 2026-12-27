---
type: FileRead
title: Inspected appChrome.tsx interface definitions
description: sed lines 950-1060 of ui-tui/src/components/appChrome.tsx
resource: agentmemory://observation/obs_mu9i43pf_c065c4ef2211
tags: ["TypeScript interfaces", "React props", "TUI component", "fileread"]
timestamp: 2026-09-20T07:35:00.287669+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

The agent inspected a slice of a React TUI component file to review TypeScript interface definitions for app chrome props and scrollbar-related components. This was a read-only code exploration with no modifications made.

## Facts
- Read lines 950-1060 of ui-tui/src/components/appChrome.tsx via sed
- Output includes props fields: modelReasoningEffort, indicatorStyle, notice, sessionStartedAt, sessionTitle, status, statusBarFields, statusColor, t, turnStartedAt, usage, voiceLabel, onSessionCountClick
- StickyPromptTrackerProps interface defined with messages, offsets, onChange, scrollRef
- TranscriptScrollbarProps interface defined with scrollRef and t
- Command ran from cwd /Users/davec/.hermes/hermes-agent with exit code 0

## Concepts
- TypeScript interfaces
- React props
- TUI component

## Files
- `ui-tui/src/components/appChrome.tsx`

_Importance: 3 · Confidence: 1_
