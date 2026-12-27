---
type: FileRead
title: Read QLPreviewingController.h system header
description: macOS QuickLook framework protocol definition
resource: agentmemory://observation/obs_mw6rhrr5_309e0b949cc9
tags: ["QuickLook framework", "QLPreviewingController protocol", "macOS SDK headers", "ファイルプレビュー", "fileread"]
timestamp: 2026-11-07T18:53:40.665896+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 3
confidence: 1
---
# Summary

Read the QLPreviewingController.h header from the macOS CommandLineTools SDK. It declares the QuickLook protocol for building custom file preview controllers, including the two key preparation methods and best-practice guidance about threading and file handle usage.

## Facts
- File path: /Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/System/Library/Frameworks/QuickLookUI.framework/Versions/A/Headers/QLPreviewingController.h
- Defines the QLPreviewingController protocol for custom file preview controllers
- Protocol includes optional methods preparePreviewOfSearchableItemWithIdentifier:queryString:completionHandler: and preparePreviewOfFileAtURL:completionHandler:
- Contains deprecated QLPreviewItemLoadingBlock typedef (unavailable on iOS/watchOS/tvOS)
- Guidance: avoid blocking main thread, avoid holding file descriptors open during preview, main preview presented by the implementing view controller

## Concepts
- QuickLook framework
- QLPreviewingController protocol
- macOS SDK headers
- ファイルプレビュー

## Files
- `/Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/System/Library/Frameworks/QuickLookUI.framework/Versions/A/Headers/QLPreviewingController.h`

_Importance: 3 · Confidence: 1_
