---
type: CommandRun
title: DXFPreview app-extension configuration in project.yml
description: Grep of project.yml lines 103-118 for the DXFPreview extension target
resource: agentmemory://observation/obs_mua0awnc_29793a6c41ef
tags: ["project.yml", "app-extension", "macOS Xcode target", "bundle identifier", "commandrun"]
timestamp: 2026-09-20T16:04:10.821539+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 2
confidence: 1
---
# Summary

A terminal grep inspected project.yml to locate the DXFPreview app-extension target. The output shows a macOS app extension wired to PreviewExtension and Shared sources, which is relevant to understanding the preview/quick-look extension setup.

## Facts
- DXFPreview is defined in project.yml at line 103 as type: app-extension with platform: macOS.
- Sources are PreviewExtension and Shared directories.
- Base settings set PRODUCT_BUNDLE_IDENTIFIER to com.davec.DXFQuickLook.Preview and PRODUCT_NAME to DXFPreview.
- Info plist path is PreviewExtension/Info.plist with CFBundleDisplayName "DXF Preview" and empty NSHumanReadableCopyright.
- The NSExtension entry begins at line 118 but was truncated by head -25, so its full contents were not captured.

## Concepts
- project.yml
- app-extension
- macOS Xcode target
- bundle identifier

## Files
- `project.yml`

_Importance: 2 · Confidence: 1_
