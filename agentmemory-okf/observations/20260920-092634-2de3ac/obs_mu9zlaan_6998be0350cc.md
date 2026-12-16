---
type: CommandRun
title: Inspect QuickLookUI Framework Headers
description: Searching for previewing methods in macOS SDK
resource: agentmemory://observation/obs_mu9zlaan_6998be0350cc
tags: ["QuickLookUI", "QLPreviewingController", "macOS SDK", "QLFilePreviewRequest", "commandrun"]
timestamp: 2026-09-20T15:44:15.452586+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 5
confidence: 1
---
# Summary

The user executed a shell command to grep the QuickLookUI framework headers for previewing capabilities. This identified the specific method signature for providing file previews via QLFilePreviewRequest.

## Facts
- QLPreviewingController protocol contains preparePreviewOfFileAtURL: and providePreviewForFileRequest:
- providePreviewForFileRequest: takes a QLFilePreviewRequest and returns a QLPreviewReply
- The relevant header is located in MacOSX27.0.sdk/System/Library/Frameworks/QuickLookUI.framework

## Concepts
- QuickLookUI
- QLPreviewingController
- macOS SDK
- QLFilePreviewRequest

## Files
- `/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.0.sdk/System/Library/Frameworks/QuickLookUI.framework/Versions/A/Headers/QLPreviewingController.h`

_Importance: 5 · Confidence: 1_
