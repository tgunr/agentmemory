---
type: FileRead
title: Read project.yml DXF Preview extension config
description: Lines 95-123 of project.yml, macOS Quick Look preview extension
resource: agentmemory://observation/obs_mua0biix_5f3277fae3fa
tags: ["Quick Look extension", "macOS app-extension", "project.yml", "fileread"]
timestamp: 2026-09-20T16:04:39.174638+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 3
confidence: 1
---
# Summary

Read lines 95-123 of project.yml, revealing the DXFPreview app-extension configuration for a macOS Quick Look plugin. This section defines build settings, bundle identifiers, and Info.plist properties for handling DXF file previews in Quick Look.

## Facts
- File: project.yml, 123 total lines, 3859 bytes
- DXFPreview is an app-extension targeting macOS
- Bundle identifier: com.davec.DXFQuickLook.Preview, product name: DXFPreview
- Info.plist located at PreviewExtension/Info.plist
- Quick Look preview extension point: com.apple.quicklook.preview
- Principal class: $(PRODUCT_MODULE_NAME).DXFPreviewProvider
- Supported content type: com.autodesk.dxf

## Concepts
- Quick Look extension
- macOS app-extension
- project.yml

## Files
- `project.yml`

_Importance: 3 · Confidence: 1_
