---
type: Search
title: Search for prompt submission patterns
description: Scanning desktop source for composer and prompt interaction logic
resource: agentmemory://observation/obs_mufmaqhx_b20dbf7f8d59
tags: ["composer patterns", "prompt submission", "interaction performance monitoring", "middleware patterns", "TypeScript", "search"]
timestamp: 2026-09-24T14:18:45.279827+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 3
confidence: 1
---
# Summary

The search was performed to locate where user prompts are submitted and how the composer component is implemented. The results point to the SDK containing core composer extension types and a performance monitoring tool that tracks composer typing.

## Facts
- Total of 256 matches found in .ts and .tsx files within the desktop src directory.
- The pattern search included 'prompt.submit', 'sendPrompt', 'onSend', and 'composer'.
- Identified 'perf-live.ts' as tracking interaction performance (resize/composer typing).
- Identified 'sdk/index.ts' as containing core composer types (ComposerMiddleware, ComposerAttachmentProvider) and session/profile logic.

## Concepts
- composer patterns
- prompt submission
- interaction performance monitoring
- middleware patterns
- TypeScript

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/debug/perf-live.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/sdk/index.ts`

_Importance: 3 · Confidence: 1_
