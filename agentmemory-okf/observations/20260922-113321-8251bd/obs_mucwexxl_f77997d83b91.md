---
type: CommandRun
title: Inspected Text Quick Look generator Info.plist metadata
description: Terminal command read system Quick Look plugin property list
resource: agentmemory://observation/obs_mucwexxl_f77997d83b91
tags: ["Quick Look generator", "Info.plist", "macOS system framework", "commandrun"]
timestamp: 2026-09-22T16:38:39.172069+00:00
source: agentmemory
session_id: 20260922_113321_8251bd
importance: 2
confidence: 1
---
# Summary

A terminal command extracted the Info.plist of Apple's system Text Quick Look generator, revealing its supported document types, version information, and Quick Look-specific runtime flags such as main-thread requirement and lack of concurrent request support. This documents the plugin's capabilities and constraints on the current macOS build.

## Facts
- Command: plutil -p /System/Library/QuickLook/Text.qlgenerator/Contents/Info.plist
- CFBundleIdentifier: com.apple.qlgenerator.text; CFBundleName: Text; version 5.0 (build 1114)
- Supported content types: public.plain-text, public.rtf, com.apple.rtfd, org.oasis-open.opendocument.text, com.apple.property-list, public.xml, public.json
- QLPreviewHeight/Width: 800; QLNeedsToBeRunInMainThread: true; QLSupportsConcurrentRequests: false
- Built with Xcode 2700 against macosx27.0.internal SDK; LSMinimumSystemVersion: 27.0

## Concepts
- Quick Look generator
- Info.plist
- macOS system framework

## Files
- `/System/Library/QuickLook/Text.qlgenerator/Contents/Info.plist`

_Importance: 2 · Confidence: 1_
