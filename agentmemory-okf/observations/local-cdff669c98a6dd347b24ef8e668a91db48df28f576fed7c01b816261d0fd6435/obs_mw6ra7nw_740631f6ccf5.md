---
type: discovery
title: Inspected QLPreviewReply.h header for data-based QuickLook previews
description: Searched macOS SDK QuickLookUI framework headers and extracted class interfaces
resource: agentmemory://observation/obs_mw6ra7nw_740631f6ccf5
tags: ["QuickLook framework", "QLPreviewReply", "data-based previews", "macOS SDK headers", "Objective-C interface", "discovery"]
timestamp: 2026-11-07T18:47:48.039603+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to locate QLPreviewReply.h in the macOS CommandLineTools SDK and grep its interface declarations. The inspection confirms QLPreviewReply supports data-based previews via attachments and a data creation block, relevant for implementing QuickLook preview generation in Objective-C/Swift code.

## Facts
- Header located at /Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/System/Library/Frameworks/QuickLookUI.framework/Versions/A/Headers/QLPreviewReply.h
- QLPreviewReplyAttachment class exposes readonly NSData* data and readonly UTType* contentType properties, with initWithData:contentType: initializer
- QLPreviewReply class exposes stringEncoding, attachments (NSDictionary<NSString*, QLPreviewReplyAttachment*>*), and title properties
- Data-based preview initializer: initWithDataOfContentType:contentSize:dataCreationBlock: takes a block returning NSData
- Other QLPreviewReply initializers include initWithContextSize:isBitmap:drawingBlock: and initWithFileURL:
- A QLPreviewReply (UI) category is declared in the header

## Concepts
- QuickLook framework
- QLPreviewReply
- data-based previews
- macOS SDK headers
- Objective-C interface

## Files
- `/Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/System/Library/Frameworks/QuickLookUI.framework/Versions/A/Headers/QLPreviewReply.h`

_Importance: 5 · Confidence: 1_
