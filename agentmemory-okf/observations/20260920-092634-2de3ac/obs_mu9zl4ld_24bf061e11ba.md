---
type: discovery
title: Inspect QuickLookUI Framework Headers
description: Exploring QLPreviewReply and QLPreviewingController interfaces
resource: agentmemory://observation/obs_mu9zl4ld_24bf061e11ba
tags: ["QuickLookUI", "QLPreviewReply", "QLPreviewingController", "macOS SDK", "UTType", "discovery"]
timestamp: 2026-09-20T15:44:08.061559+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 5
confidence: 1
---
# Summary

The user executed grep commands against the macOS SDK headers for QuickLookUI to understand the API surface for previewing content. This investigation reveals how to implement custom QuickLook previews using QLPreviewReply and the QLPreviewingController protocol.

## Facts
- QLPreviewReply supports initialization via context size, file URL, or UTType data creation blocks.
- QLPreviewReplyAttachment contains NSData and UTType.
- QLPreviewingController protocol includes methods for preparing previews using identifiers and query strings.
- QLPreviewReply has a specific UI category for PDF document creation via initForPDFWithPageSize.

## Concepts
- QuickLookUI
- QLPreviewReply
- QLPreviewingController
- macOS SDK
- UTType

## Files
- `/System/Library/Frameworks/QuickLookUI.framework/Versions/A/Headers/QLPreviewReply.h`
- `/System/Library/Frameworks/QuickLookUI.framework/Versions/A/Headers/QLPreviewingController.h`

_Importance: 5 · Confidence: 1_
