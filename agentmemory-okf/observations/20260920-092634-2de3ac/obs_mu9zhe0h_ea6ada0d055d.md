---
type: file_write
title: Created XcodeGen project.yml for DXF Quick Look app
description: macOS 14.0 Quick Look extension project with thumbnail and preview targets
resource: agentmemory://observation/obs_mu9zhe0h_ea6ada0d055d
tags: ["XcodeGen", "Quick Look extension", "UTI declaration", "ad-hoc code signing", "macOS app extension", "file_write"]
timestamp: 2026-09-20T15:41:13.647268+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 7
confidence: 1
---
# Summary

Created the XcodeGen project definition for a macOS DXF Quick Look app. It defines a host application that registers the com.autodesk.dxf UTI plus two embedded app extensions (thumbnail and preview) that match on that UTI. Ad-hoc signing is configured so quicklookd can load the extensions locally without a paid Developer ID team.

## Facts
- Written to /Users/davec/Work/spotlights/DXF/project.yml (3855 bytes)
- XcodeGen project with three targets: DXFQuickLook host app, DXFThumbnail extension, DXFPreview extension
- Bundle IDs: com.davec.DXFQuickLook, com.davec.DXFQuickLook.Thumbnail, com.davec.DXFQuickLook.Preview
- Deployment target macOS 14.0, Swift 5.0, MARKETING_VERSION 0.1.0
- Ad-hoc signing configured (CODE_SIGN_IDENTITY "-", CODE_SIGNING_REQUIRED NO) for local quicklookd loading
- Host app declares com.autodesk.dxf UTI with .dxf extension and MIME types image/vnd.dxf and application/dxf
- Thumbnail extension uses com.apple.quicklook.thumbnail point with QLSupportedContentTypes com.autodesk.dxf
- Preview extension uses com.apple.quicklook.preview point with QLSupportedContentTypes com.autodesk.dxf
- Both extensions share the Shared source directory
- Swift strict concurrency minimal, hardened runtime disabled

## Concepts
- XcodeGen
- Quick Look extension
- UTI declaration
- ad-hoc code signing
- macOS app extension

## Files
- `/Users/davec/Work/spotlights/DXF/project.yml`

_Importance: 7 · Confidence: 1_
