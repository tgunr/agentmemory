---
type: CommandRun
title: Inspected QLPreviewProvider header and QuickLookUI modulemap
description: macOS SDK QuickLook framework API and Swift module exposure check
resource: agentmemory://observation/obs_mw6pst7j_20aaac7170de
tags: ["QuickLookUI", "QLPreviewProvider", "NSExtensionRequestHandling", "module.modulemap", "Swift module map", "commandrun"]
timestamp: 2026-11-07T18:06:16.539996+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 2
confidence: 1
---
# Summary

A terminal command inspected the macOS SDK header for QLPreviewProvider and the QuickLookUI module map to confirm the class declaration and Swift module exposure. The header shows QLPreviewProvider inherits from NSObject and conforms to NSExtensionRequestHandling, while the module map exports the umbrella header and transitive modules.

## Facts
- QLPreviewProvider.h declares @interface QLPreviewProvider : NSObject <NSExtensionRequestHandling>.
- The interface is annotated API_AVAILABLE(ios(15.0), macos(12.0)) API_UNAVAILABLE(watchos,tvos) with default visibility.
- QuickLookUI module.modulemap defines a framework module QuickLookUI with umbrella header QuickLookUI.h, export *, and module * { export * }.
- The terminal command exited with code 0.

## Concepts
- QuickLookUI
- QLPreviewProvider
- NSExtensionRequestHandling
- module.modulemap
- Swift module map

## Files
- `/Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/System/Library/Frameworks/QuickLookUI.framework/Versions/A/Headers/QLPreviewProvider.h`
- `/Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/System/Library/Frameworks/QuickLookUI.framework/Versions/A/Modules/module.modulemap`

_Importance: 2 · Confidence: 1_
