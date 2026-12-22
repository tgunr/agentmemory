---
type: CommandRun
title: Explored QuickLookUI QLPreviewReply class headers
description: Searched macOS27.0 SDK QuickLookUI framework headers for QLPreviewReply references
resource: agentmemory://observation/obs_mua0aqvt_4d53d83ed67a
tags: ["QuickLookUI framework", "QLPreviewReply", "macOS SDK headers", "Objective-C interface", "commandrun"]
timestamp: 2026-09-20T16:04:03.346055+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 4
confidence: 1
---
# Summary

Ran grep commands against the macOS27.0 SDK QuickLookUI framework headers to locate the QLPreviewReply class definition and related interfaces. Confirmed QLPreviewReply is an NSObject subclass with attachments property and is used in QLPreviewingController's preview completion handler. This exploration supports understanding how to implement Quick Look preview replies in a macOS application.

## Facts
- SDK path: /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.0.sdk
- QLPreviewReply.h located at QuickLookUI.framework/Versions/A/Headers/QLPreviewReply.h
- QLPreviewReply interface declared at line 41: @interface QLPreviewReply : NSObject
- QLPreviewReplyAttachment interface declared at line 20: @interface QLPreviewReplyAttachment : NSObject
- QLPreviewReply (UI) category declared at line 94
- QLPreviewingController.h references QLPreviewReply at line 73 via providePreviewForFileRequest:completionHandler:

## Concepts
- QuickLookUI framework
- QLPreviewReply
- macOS SDK headers
- Objective-C interface

## Files
- `/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.0.sdk/System/Library/Frameworks/QuickLookUI.framework/Versions/A/Headers/QLPreviewReply.h`
- `/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.0.sdk/System/Library/Frameworks/QuickLookUI.framework/Versions/A/Headers/QLPreviewingController.h`

_Importance: 4 · Confidence: 1_
