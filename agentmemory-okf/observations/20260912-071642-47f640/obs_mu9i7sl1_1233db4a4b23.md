---
type: discovery
title: IPC handler hermes:readFileText reads plugin source via preview channel
description: apps/desktop/electron/main.ts lines ~16815-16845
resource: agentmemory://observation/obs_mu9i7sl1_1233db4a4b23
tags: ["Electron IPC main handler", "desktop plugin source loading", "文本预览截断 / text preview truncation", "discovery"]
timestamp: 2026-09-20T07:37:52.497907+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 6
confidence: 1
---
# Summary

Inspected the hermes:readFileText IPC handler in the Electron main process. It performs a bounded text-preview read with truncation at 512 KiB, but an inline comment warns that desktop plugins load their full source through this same channel, implying a potential gap between preview semantics and plugin source loading.

## Facts
- Electron IPC handler 'hermes:readFileText' opens a file handle and reads up to TEXT_PREVIEW_MAX_BYTES (512 KiB) for text preview.
- Handler returns binary flag, byteSize, language, mimeType, resolved path, text, and truncated flag.
- Comment notes runtime desktop plugins load their FULL source through this door, and preview read silently truncates at 512 KiB.
- Working directory: /Users/davec/.hermes/hermes-agent; command exited with code 0.

## Concepts
- Electron IPC main handler
- desktop plugin source loading
- 文本预览截断 / text preview truncation

## Files
- `apps/desktop/electron/main.ts`

_Importance: 6 · Confidence: 1_
