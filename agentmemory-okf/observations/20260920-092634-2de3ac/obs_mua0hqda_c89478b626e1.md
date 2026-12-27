---
type: CommandRun
title: Inspect macOS 27 ExtensionKit headers for Quick Look extension points
description: Terminal search in the Xcode macOS SDK 27.0 ExtensionKit framework headers
resource: agentmemory://observation/obs_mua0hqda_c89478b626e1
tags: ["macOS ExtensionKit", "Quick Look extension", "Xcode macOS SDK", "Objective-C and Swift headers", "extension point identifiers", "commandrun"]
timestamp: 2026-09-20T16:09:29.275715+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 3
confidence: 1
---
# Summary

The terminal command inspected the macOS 27 SDK's ExtensionKit framework for Quick Look extension APIs. Header discovery succeeded, but targeted searches for the listed extension symbols and secure Quick Look extension identifiers returned no matches, so this SDK snapshot did not reveal those symbols in the inspected headers.

## Facts
- The command resolved the macOS SDK and inspected ExtensionKit.framework under MacOSX27.0.sdk.
- Found ExtensionKit headers EXAppExtensionBrowserViewController.h, ExtensionKit.h, and EXHostViewController.h, plus Swift module interfaces for arm64e and x86_64.
- Grep for EXExtension, EXHostingViewController, and EXExtensionPoint in ExtensionKit headers returned no matching lines; an EXExtension.h check also produced no output.
- Grep for com.apple.quicklook.thumbnail and com.apple.quicklook.preview in ExtensionKit headers returned no matching lines.
- The command exited with code 0.

## Concepts
- macOS ExtensionKit
- Quick Look extension
- Xcode macOS SDK
- Objective-C and Swift headers
- extension point identifiers

## Files
- `/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.0.sdk/System/Library/Frameworks/ExtensionKit.framework/Versions/A/Headers/EXAppExtensionBrowserViewController.h`
- `/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.0.sdk/System/Library/Frameworks/ExtensionKit.framework/Versions/A/Headers/ExtensionKit.h`
- `/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.0.sdk/System/Library/Frameworks/ExtensionKit.framework/Versions/A/Headers/EXHostViewController.h`
- `/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.0.sdk/System/Library/Frameworks/ExtensionKit.framework/Versions/A/Modules/ExtensionKit.swiftmodule/arm64e-apple-macos.swiftinterface`
- `/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.0.sdk/System/Library/Frameworks/ExtensionKit.framework/Versions/A/Modules/ExtensionKit.swiftmodule/x86_64-apple-macos.swiftinterface`

_Importance: 3 · Confidence: 1_
