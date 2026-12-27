---
type: FileRead
title: Extracted DXF Preview extension config from project.yml
description: sed printed lines 100-140 of /Users/davec/Desktop/DXF/project.yml
resource: agentmemory://observation/obs_mw6ri02k_a7e484f731d1
tags: ["Xcode project configuration", "QuickLook extension", "UTI registration", "macOS app extension", "fileread"]
timestamp: 2026-11-07T18:53:51.447840+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 4
confidence: 1
---
# Summary

A terminal sed command extracted lines 100-140 from project.yml, revealing the DXFPreview QuickLook app-extension configuration. The file registers the extension with multiple DXF-related UTIs and sets up the QuickLook extension point with non-data-based preview behavior.

## Facts
- Command: sed -n '100,140p' /Users/davec/Desktop/DXF/project.yml, exit_code 0
- Defines DXFPreview as a macOS app-extension using QuickLookUI framework
- Bundle identifier: com.davec.DXFQuickLook2.Preview, product name: DXFPreview
- Supported content types: com.autodesk.mac.dxf, com.autodesk.dxf, com.atomicgeese.dxf, com.canva.affinity.dxf
- Extension point: com.apple.quicklook.preview, principal class: $(PRODUCT_MODULE_NAME).DXFPreviewProvider
- QLIsDataBasedPreview: false, QLSupportsSearchableItems: false
- Build scheme named DXFQuickLook is present

## Concepts
- Xcode project configuration
- QuickLook extension
- UTI registration
- macOS app extension

## Files
- `/Users/davec/Desktop/DXF/project.yml`

_Importance: 4 · Confidence: 1_
