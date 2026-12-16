---
type: CommandRun
title: Git commit: Refactor project structure and fix install scripts
description: Moving Xcode sources to subdirectory to prevent build artifacts in repo root
resource: agentmemory://observation/obs_mw9ptovw_0abc8f2f4630
tags: ["Xcode project structure", "codesign xattrs", "gitignore configuration", "shell script refactoring", "xcodegen", "commandrun"]
timestamp: 2026-11-09T20:30:16.120195+00:00
source: agentmemory
session_id: local-e9faad17b851415562080c7ac786bbf23870d766696441da958c3ce6b4883667
importance: 7
confidence: 1
---
# Summary

The user committed a significant structural change to the repository. This reorganization moves build-sensitive Xcode sources into a subdirectory and corrects broken installation scripts that were referencing an outdated product name.

## Facts
- Moved source files from repo root to QuickLook/ directory
- Updated scripts/install.sh and scripts/uninstall.sh to use correct PRODUCT_NAME "CAD Quick Look.app"
- Updated .gitignore to exclude DerivedData, dSYM, analysis artifacts, xmp/imgtagplus sidecars, and large submodules
- The move prevents build products on Desktop from picking up FinderInfo xattrs which break codesign

## Concepts
- Xcode project structure
- codesign xattrs
- gitignore configuration
- shell script refactoring
- xcodegen

## Files
- `QuickLook/`
- `scripts/install.sh`
- `scripts/uninstall.sh`
- `.gitignore`

_Importance: 7 · Confidence: 1_
