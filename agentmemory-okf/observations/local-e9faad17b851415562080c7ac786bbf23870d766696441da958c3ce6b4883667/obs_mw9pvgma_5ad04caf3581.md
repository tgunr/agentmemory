---
type: file_edit
title: Patched quicklook-extensions skill: DerivedData, PRODUCT_NAME, xcodegen guidance
description: Two skill patches documenting Xcode build/codesign pitfalls and project.yml placement
resource: agentmemory://observation/obs_mw9pvgma_5ad04caf3581
tags: ["Xcode DerivedData", "codesign resource fork detritus error", "extended attributes xattr", "cloud-synced folders Google Drive FileProvider", "XcodeGen project.yml", "PRODUCT_NAME build setting", "Quick Look extension", "install.sh / uninstall.sh scripts", "file_edit"]
timestamp: 2026-11-09T20:31:38.718695+00:00
source: agentmemory
session_id: local-e9faad17b851415562080c7ac786bbf23870d766696441da958c3ce6b4883667
importance: 4
confidence: 1
---
# Summary

The quicklook-extensions skill was patched twice to harden its reinstall/refresh and XcodeGen sections. The first patch documents why DerivedData must live under ~/Library/Developer/Xcode/DerivedData rather than cloud-synced paths, and warns that hardcoded .app names in install/uninstall scripts fail silently after a PRODUCT_NAME change. The second patch clarifies that project.yml only works alongside its sources and that the adjacent .xcodeproj is generated output to be regenerated, not hand-edited.

## Facts
- Keep DerivedData outside the repo and outside any cloud-synced folder; use -derivedDataPath ~/Library/Developer/Xcode/DerivedData/<Project>
- Building with -derivedDataPath under a Google Drive / FileProvider tree (e.g. ~/Desktop) stamps products with FinderInfo xattrs, causing codesign to fail with "resource fork, Finder information, or similar detritus not allowed"
- xattr -cr on the product is a losing race because the sync client re-adds the xattrs
- Hardcoding the app name in scripts/install.sh / uninstall.sh breaks silently when PRODUCT_NAME changes: build succeeds, then the script dies on its own "expected product not found" check
- After renaming a target, grep scripts for the old name (grep -rn '\.app\|PRODUCT_NAME' scripts/) and mirror PRODUCT_NAME in one variable
- Reinstall step copies with cp -R <DerivedData>/Build/Products/Release/App.app ~/Applications/
- project.yml must sit next to the sources it describes; xcodegen generate fails spec validation in a parent directory with source paths relative to a subdirectory
- The .xcodeproj beside project.yml is generated output: regenerate it after moving or adding a source file rather than adding file references by hand

## Concepts
- Xcode DerivedData
- codesign resource fork detritus error
- extended attributes xattr
- cloud-synced folders Google Drive FileProvider
- XcodeGen project.yml
- PRODUCT_NAME build setting
- Quick Look extension
- install.sh / uninstall.sh scripts
- skill patch

## Files
- `project.yml`
- `scripts/install.sh`
- `scripts/uninstall.sh`

_Importance: 4 · Confidence: 1_
