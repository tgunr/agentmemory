---
type: CommandRun
title: Inspected DXF repo layout and git status
description: Listing of ~/Desktop/DXF with git status/branch overview
resource: agentmemory://observation/obs_mw9phe2b_3aebc1030fd8
tags: ["git status", "git submodules", "Xcode project structure", "QuickLook preview extension", "working tree changes", "commandrun"]
timestamp: 2026-11-09T20:20:42.223085+00:00
source: agentmemory
session_id: local-e9faad17b851415562080c7ac786bbf23870d766696441da958c3ce6b4883667
importance: 4
confidence: 1
---
# Summary

The agent surveyed the DXF desktop project directory and its git state. The working tree shows a large restructuring: the original Xcode project/Swift sources (App, PreviewExtension, ThumbnailExtension, Shared, project.yml) are deleted from the working tree while a new QuickLook/ directory and various tooling/config files are untracked, and submodules appear out of sync. This baseline is important before making any commits or build changes.

## Facts
- Repo root is /Users/davec/Desktop/DXF on branch master at commit 599b0b6 "Add image-classifier and inlay-colorizer submodules".
- Top-level entries include .git, .gitignore, .gitmodules, .kilo/, .mcp.json, .vscode/, DXF.code-workspace, Document.dxf (346 KB), Fixtures/, QuickLook/, Samples/ (~108 entries), dxf-out/ (~13,449 entries), dxf-quicklook/, image-classifier/, inlay-colorizer/, imgtagplus/, scripts/.
- Symlink "DXF Files" points to /Volumes/design/DXF (currently untracked).
- Document_digest.json, Document_verdict.json, .kilo/, .mcp.json, DXF.code-workspace, QuickLook/ are untracked.
- Tracked files reported deleted: App/Info.plist, App/main.swift, DXFQuickLook.xcodeproj/project.pbxproj and its xcscheme, PreviewExtension/DXFPreview-Bridging-Header.h, PreviewExtension/DXFPreview.xcconfig, PreviewExtension/DXFPreviewProvider.swift, PreviewExtension/Info.plist, Shared/DXFPreviewRenderer.swift, ThumbnailExtension/DXFThumbnailProvider.swift, ThumbnailExtension/Info.plist, project.yml.
- Submodules: dxf-quicklook has modified content (m), image-classifier and inlay-colorizer marked modified submodules (M).
- scripts/install.sh is modified; Samples/ contains many untracked *_preview.png, .xmp, and .imgtagplus.json artifacts including duplicate " 2"/" 3" copies.

## Concepts
- git status
- git submodules
- Xcode project structure
- QuickLook preview extension
- working tree changes

## Files
- `/Users/davec/Desktop/DXF`
- `/Users/davec/Desktop/DXF/project.yml`
- `/Users/davec/Desktop/DXF/DXF.code-workspace`
- `/Users/davec/Desktop/DXF/scripts/install.sh`
- `/Users/davec/Desktop/DXF/.gitmodules`

_Importance: 4 · Confidence: 1_
