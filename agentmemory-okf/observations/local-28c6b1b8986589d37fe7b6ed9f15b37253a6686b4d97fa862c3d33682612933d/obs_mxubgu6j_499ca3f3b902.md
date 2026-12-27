---
type: Search
title: Search draft/prefill handling in desktop chat
description: Grep found composer prefill and draft prop references; no direct searchParams draft usage listed.
resource: agentmemory://observation/obs_mxubgu6j_499ca3f3b902
tags: ["grep search", "composer prefill handling", "draft prop", "React TypeScript", "attachment queue", "search"]
timestamp: 2026-12-19T11:11:13.867722+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 2
confidence: 1
---
# Summary

The search targeted URL draft/prefill plumbing in the desktop chat app but surfaced no direct searchParams draft usage. It instead identified prefill-aware attachment handling in composer hooks and a draft prop in a portal sidebar component.

## Facts
- Searched from /home/davec/.hermes/hermes-agent/apps/desktop/src using grep across app/chat, app/routes*.tsx, and app/index.tsx for searchParams.get('draft'), searchParams.get("draft"), prefill, and draft=, excluding test files and limiting to 20 results.
- app/chat/composer/hooks/return-slash-files.ts:31 defines an attachment callback accepting { prefill, text }, and line 53 skips processing files when !prefill.
- app/chat/composer/hooks/use-composer-queue.ts:474 tracks unconsumed state as a ComposerAttachment array paired with { prefill: boolean; text?: string } or null, and line 487 invokes onAttachmentsUnconsumed with that shape.
- app/chat/sidebar/portal/portal-agent-projects.tsx:720 passes draft={draft} to a component.

## Concepts
- grep search
- composer prefill handling
- draft prop
- React TypeScript
- attachment queue

## Files
- `app/chat/composer/hooks/return-slash-files.ts`
- `app/chat/composer/hooks/use-composer-queue.ts`
- `app/chat/sidebar/portal/portal-agent-projects.tsx`

_Importance: 2 · Confidence: 1_
