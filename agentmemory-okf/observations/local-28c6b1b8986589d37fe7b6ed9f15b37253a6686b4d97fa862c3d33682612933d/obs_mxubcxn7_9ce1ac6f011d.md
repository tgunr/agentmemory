---
type: WebFetch
title: Inspected PopClip pasteboard API types
description: Fetched PopClip TypeScript declarations for clipboard access
resource: agentmemory://observation/obs_mxubcxn7_9ce1ac6f011d
tags: ["PopClip", "TypeScript declarations", "Pasteboard API", "clipboard UTIs", "webfetch"]
timestamp: 2026-12-19T11:08:11.731483+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 5
confidence: 1
---
# Summary

Fetched the PopClip type definitions and extracted the Pasteboard, PasteboardContent, PasteOptions, and CopyOptions interfaces. This provides the clipboard shape and operation options needed when implementing PopClip extension behavior.

## Facts
- The Pasteboard interface exposes text: string and content: PasteboardContent.
- PasteboardContent supports optional string values for "public.utf8-plain-text", "public.html", and "public.rtf".
- PasteOptions includes an optional restore flag with a default of false.
- CopyOptions includes an optional notify flag with a default of true.
- The declarations also define a RichString class for formatted text construction.
- The global pasteboard declaration was only partially visible because the output was truncated.

## Concepts
- PopClip
- TypeScript declarations
- Pasteboard API
- clipboard UTIs

_Importance: 5 · Confidence: 1_
