---
type: CommandRun
title: ExtensionKit framework header and system extension reconnaissance
description: Searched EXAppExtensionBrowserViewController, EXHostViewController, and installed .appex bundles
resource: agentmemory://observation/obs_mua0kdrs_498c77e90ce5
tags: ["ExtensionKit framework", "EXAppExtensionBrowserViewController", "EXHostViewController", "macOS app extensions", ".appex", "CoreSimulator", "commandrun"]
timestamp: 2026-09-20T16:11:32.917932+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 5
confidence: 1
---
# Summary

An investigative terminal command queried the macOS ExtensionKit framework headers to confirm EXAppExtensionBrowserViewController and EXHostViewController declarations, then enumerated non-user-built .appex extensions and QuickLook generators. The findings show ExtensionKit provides host view controller infrastructure for app extensions, and several system extensions exist in the iOS simulator runtime. This matters for understanding hosted extension integration on macOS.

## Facts
- EXAppExtensionBrowserViewController.h exists at MacOSX27.0.sdk ExtensionKit headers, declaring both NSViewController (line 40) and UIViewController (line 57) variants
- ExtensionKit.h imports EXHostViewController.h; EXHostViewController : NSViewController/UIViewController with EXHostViewControllerDelegate protocol and hostViewControllerDidActivate: method
- Multiple system .appex bundles found under CoreSimulator iOS 27.0 runtime including SpringBoardDiagnosticExtension, AccessibilityControlsExtension, and ShortcutsTopHitsExtension
- QuickLook generator search was executed for /Library and ~/Library Application Support/QuickLook (output truncated)

## Concepts
- ExtensionKit framework
- EXAppExtensionBrowserViewController
- EXHostViewController
- macOS app extensions
- .appex
- CoreSimulator

## Files
- `/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.0.sdk/System/Library/Frameworks/ExtensionKit.framework/Versions/A/Headers/EXAppExtensionBrowserViewController.h`
- `/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.0.sdk/System/Library/Frameworks/ExtensionKit.framework/Versions/A/Headers/EXHostViewController.h`

_Importance: 5 · Confidence: 1_
