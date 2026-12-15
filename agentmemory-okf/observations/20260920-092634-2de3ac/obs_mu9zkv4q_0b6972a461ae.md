---
type: discovery
title: Inspect macOS QuickLook SDK Headers
description: Exploring QLPreviewingController and related preview APIs
resource: agentmemory://observation/obs_mu9zkv4q_0b6972a461ae
tags: ["QuickLook", "QLPreviewingController", "Preview Extension", "macOS SDK", "API Deprecation", "discovery"]
timestamp: 2026-09-20T15:43:55.801475+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 5
confidence: 1
---
# Summary

The user executed a shell command to grep macOS SDK headers for QuickLook-related components. This investigation confirms that legacy QLGenerator properties and request functions are deprecated in favor of QLPreviewingController in Preview Extensions.

## Facts
- The old QLGenerator-based APIs (e.g., QLPreviewRequestGetTypeID, kQLPreviewPropertyDisplayNameKey) are deprecated as of macOS 12.0.
- The modern replacement for providing previews is using a QLPreviewingController within a Preview Extension.
- The SDK path used is MacOSX27.0.sdk.

## Concepts
- QuickLook
- QLPreviewingController
- Preview Extension
- macOS SDK
- API Deprecation

## Files
- `/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.0.sdk/System/Library/Frameworks/QuickLook.framework/Headers/QLGenerator.h`

_Importance: 5 · Confidence: 1_
