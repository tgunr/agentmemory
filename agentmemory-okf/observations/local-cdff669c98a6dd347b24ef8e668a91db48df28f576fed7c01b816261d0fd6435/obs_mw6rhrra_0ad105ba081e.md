---
type: FileRead
title: Read QuickLook QLPreviewReply.h system header
description: macOS SDK QuickLookUI framework header at QLPreviewReply.h
resource: agentmemory://observation/obs_mw6rhrra_0ad105ba081e
tags: ["QuickLook framework", "QLPreviewReply", "Objective-C header", "data-based previews", "fileread"]
timestamp: 2026-11-07T18:53:40.665854+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 2
confidence: 1
---
# Summary

Read the QLPreviewReply.h header from the macOS QuickLookUI framework. It defines QLPreviewReply and QLPreviewReplyAttachment Objective-C classes used to generate data-based QuickLook previews, including HTML attachments via cid: URLs, context-based drawing, and file URL or data-based preview creation.

## Facts
- File path: /Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/System/Library/Frameworks/QuickLookUI.framework/Versions/A/Headers/QLPreviewReply.h
- QLPreviewReplyAttachment class (iOS 15.0+, macOS 12.0+) provides data and content type for HTML preview attachments
- QLPreviewReply class has properties: stringEncoding, attachments (NSDictionary<NSString*, QLPreviewReplyAttachment*>), title
- QLPreviewReply initializers include initWithContextSize:isBitmap:drawingBlock:, initWithFileURL:, and initWithContentType:contentSize:dataCreationBlock:
- Supported preview content types: UTTypeImage, UTTypePDF, UTTypeHTML, UTTypeXML, UTTypePlainText, UTTypeRTF, UTTypeRTFD, UTTypeMovie, UTTypeAudio
- Copyright Apple Inc. 2020; API unavailable on watchOS and tvOS

## Concepts
- QuickLook framework
- QLPreviewReply
- Objective-C header
- data-based previews

## Files
- `/Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/System/Library/Frameworks/QuickLookUI.framework/Versions/A/Headers/QLPreviewReply.h`

_Importance: 2 · Confidence: 1_
