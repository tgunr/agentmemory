---
type: FileRead
title: project.yml macOS DXF Quick Look configuration
description: Read lines 40-134 of project.yml Tuist manifest
resource: agentmemory://observation/obs_mub0dfsd_9d53b409bc5c
tags: ["Tuist project.yml", "macOS Quick Look extensions", "Uniform Type Identifiers (UTI)", "Info.plist configuration", "fileread"]
timestamp: 2026-09-21T08:53:55.112252+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 3
confidence: 1
---
# Summary

Read lines 40-134 of project.yml, a Tuist manifest defining a macOS DXF Quick Look app with two app extensions. The configuration registers com.autodesk.dxf and com.autodesk.mac.dxf UTIs, sets up thumbnail and preview Quick Look extensions with respective bundle identifiers, and defines a build scheme for the DXFQuickLook target.

## Facts
- File path: project.yml
- Lines read: 40-134 (offset 40, limit 95)
- App name: DXF Quick Look, CFBundleName: DXF Quick Look
- LSMinimumSystemVersion: 14.0
- Imported UTI: com.autodesk.dxf (AutoCAD Drawing Exchange Format)
- Document type: AutoCAD DXF Drawing, role Viewer, Alternate handler rank
- DXFThumbnail extension: bundle com.davec.DXFQuickLook.Thumbnail, extension point com.apple.quicklook.thumbnail
- DXFPreview extension: bundle com.davec.DXFQuickLook.Preview, extension point com.apple.quicklook.preview
- Both extensions support content types com.autodesk.dxf and com.autodesk.mac.dxf
- Build scheme DXFQuickLook builds DXFQuickLook target

## Concepts
- Tuist project.yml
- macOS Quick Look extensions
- Uniform Type Identifiers (UTI)
- Info.plist configuration

## Files
- `project.yml`

_Importance: 3 · Confidence: 1_
