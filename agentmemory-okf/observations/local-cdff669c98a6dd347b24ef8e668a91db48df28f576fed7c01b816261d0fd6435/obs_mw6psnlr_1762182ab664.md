---
type: CommandRun
title: Located QLPreview headers in QuickLookUI framework
description: Explored macOS SDK for QuickLook preview provider declarations
resource: agentmemory://observation/obs_mw6psnlr_1762182ab664
tags: ["QuickLook framework", "QLPreviewProvider", "macOS SDK headers", "framework module map", "commandrun"]
timestamp: 2026-11-07T18:06:09.274129+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 4
confidence: 1
---
# Summary

Ran a terminal command to locate QLPreview-related header files in the macOS Command Line Tools SDK. The search identified QLPreviewProvider.h and QLPreviewingController.h within the QuickLookUI framework, confirming the framework's header layout and that it ships a module map rather than Swift interface files. This matters for understanding how to integrate Quick Look preview functionality in a project targeting this SDK.

## Facts
- SDK path: /Library/Developer/CommandLineTools/SDKs/MacOSX.sdk
- Found QLPreviewProvider.h at QuickLookUI.framework/Versions/A/Headers/QLPreviewProvider.h
- Found QLPreviewingController.h at QuickLookUI.framework/Versions/A/Headers/QLPreviewingController.h
- QuickLookUI.framework Modules directory contains module.modulemap, no .swiftinterface files present
- Exit code 0, command completed successfully

## Concepts
- QuickLook framework
- QLPreviewProvider
- macOS SDK headers
- framework module map

## Files
- `/Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/System/Library/Frameworks/QuickLookUI.framework/Versions/A/Headers/QLPreviewProvider.h`
- `/Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/System/Library/Frameworks/QuickLookUI.framework/Versions/A/Headers/QLPreviewingController.h`
- `/Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/System/Library/Frameworks/QuickLookUI.framework/Modules/module.modulemap`

_Importance: 4 · Confidence: 1_
