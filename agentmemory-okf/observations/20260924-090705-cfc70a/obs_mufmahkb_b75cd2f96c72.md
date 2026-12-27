---
type: Search
title: Search for shell execution and chat input references
description: Searched desktop src TS/JS files for ShellExec, shell.exec, bang, sendMessage, onSend, useChatInput, ChatInput
resource: agentmemory://observation/obs_mufmahkb_b75cd2f96c72
tags: ["shell execution", "chat input", "queue panel", "console preview", "search"]
timestamp: 2026-09-24T14:18:33.705174+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 3
confidence: 1
---
# Summary

The search returned a broad set of chat, queue, console, icon, and commit-parsing references. The visible results do not indicate a specific shell execution implementation and include UI send callbacks rather than command execution logic.

## Facts
- Search matched 183 total occurrences across TS/TSX/JS/JSX files under apps/desktop/src.
- Shown matches include icon aliases in lib/icons.ts, conventional commit header parsing in lib/commit-changelog.ts, queue panel send/edit/resume/steer actions, and preview console onSend affordance.
- Results were truncated after 60 matches; use offset=60 or a narrower pattern for remaining results.

## Concepts
- shell execution
- chat input
- queue panel
- console preview

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/icons.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/commit-changelog.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/composer/queue-panel.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/right-rail/preview-console.tsx`

_Importance: 3 · Confidence: 1_
