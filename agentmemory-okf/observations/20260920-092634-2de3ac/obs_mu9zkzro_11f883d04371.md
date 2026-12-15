---
type: discovery
title: Locate and inspect QuickLook headers
description: Searching macOS SDK for QLPreviewReply.h and QLThumbnailReply.h
resource: agentmemory://observation/obs_mu9zkzro_11f883d04371
tags: ["QuickLook", "macOS SDK", "Core Graphics", "Thumbnail generation", "Objective-C", "discovery"]
timestamp: 2026-09-20T15:44:01.809366+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 4
confidence: 1
---
# Summary

The agent located the QuickLook framework headers within the macOS SDK. It inspected QLThumbnailReply.h to understand how to provide thumbnails using drawing blocks or file URLs.

## Facts
- QLPreviewReply.h is located in QuickLookUI.framework
- QLThumbnailReply.h is located in QuickLookThumbnailing.framework
- QLThumbnailReply supports creating replies via drawing blocks (Core Graphics or AppKit/UIKit context) or via file URL
- QLThumbnailReply.extensionBadge property is available on macOS 12.0+

## Concepts
- QuickLook
- macOS SDK
- Core Graphics
- Thumbnail generation
- Objective-C

## Files
- `/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.0.sdk/System/Library/Frameworks/QuickLookUI.framework/Versions/A/Headers/QLPreviewReply.h`
- `/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.0.sdk/System/Library/Frameworks/QuickLookThumbnailing.framework/Headers/QLThumbnailReply.h`

_Importance: 4 · Confidence: 1_
