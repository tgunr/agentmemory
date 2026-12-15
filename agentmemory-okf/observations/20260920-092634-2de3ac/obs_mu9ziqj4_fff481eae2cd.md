---
type: FileRead
title: Read QLThumbnailProvider.h Header
description: Inspecting macOS QuickLookThumbnailing framework API
resource: agentmemory://observation/obs_mu9ziqj4_fff481eae2cd
tags: ["QuickLook", "macOS SDK", "Objective-C", "Thumbnail generation", "fileread"]
timestamp: 2026-09-20T15:42:16.525285+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 2
confidence: 1
---
# Summary

The file content of QLThumbnailProvider.h was retrieved to understand the interface for providing QuickLook thumbnails. This header defines how to respond to thumbnail requests using drawing blocks or image file URLs.

## Facts
- Class QLThumbnailProvider inherits from NSObject
- Method provideThumbnailForFileRequest:completionHandler: takes a QLFileThumbnailRequest and a completion handler
- Completion handler returns an optional QLThumbnailReply or an NSError
- API available on iOS 11.0+ and macOS 10.15+

## Concepts
- QuickLook
- macOS SDK
- Objective-C
- Thumbnail generation

## Files
- `/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.0.sdk/System/Library/Frameworks/QuickLookThumbnailing.framework/Headers/QLThumbnailProvider.h`

_Importance: 2 · Confidence: 1_
