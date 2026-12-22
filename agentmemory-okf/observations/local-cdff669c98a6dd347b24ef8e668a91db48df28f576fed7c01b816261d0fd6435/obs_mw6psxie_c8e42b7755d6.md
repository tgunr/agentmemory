---
type: FileRead
title: Read QLPreviewProvider.h Quick Look header
description: Inspected macOS SDK Quick LookUI header for preview extension provider interface.
resource: agentmemory://observation/obs_mw6psxie_c8e42b7755d6
tags: ["Quick Look", "QLPreviewProvider", "QLPreviewingController", "NSExtensionRequestHandling", "SDK header guards", "fileread"]
timestamp: 2026-11-07T18:06:22.114688+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 2
confidence: 1
---
# Summary

The read inspected an Apple Quick Look SDK header defining the QLPreviewProvider extension entrypoint. This is relevant for implementing or understanding Quick Look preview extensions on iOS and macOS.

## Facts
- QLPreviewProvider is declared in the QuickLookUI framework header with API availability iOS 15.0 and macOS 12.0.
- The interface is unavailable on watchOS and tvOS and inherits from NSObject while conforming to NSExtensionRequestHandling.
- Documentation says data-based preview extensions should subclass QLPreviewProvider in their principal object and conform to QLPreviewingController.
- Header uses a __has_include guard to import QuickLookSupport/QLPreviewProvider.h when available, otherwise declares the class locally.
- The file is 27 lines and 657 bytes.

## Concepts
- Quick Look
- QLPreviewProvider
- QLPreviewingController
- NSExtensionRequestHandling
- SDK header guards

## Files
- `/Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/System/Library/Frameworks/QuickLookUI.framework/Versions/A/Headers/QLPreviewProvider.h`

_Importance: 2 · Confidence: 1_
