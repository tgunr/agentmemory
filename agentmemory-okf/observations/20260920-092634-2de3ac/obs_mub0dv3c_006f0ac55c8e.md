---
type: CommandRun
title: DXF QuickLook installer build fails at code signing
description: Ran scripts/install.sh with DEST=$HOME/Applications; Xcode Release build failed
resource: agentmemory://observation/obs_mub0dv3c_006f0ac55c8e
tags: ["Xcode build failure", "code signing", "macOS QuickLook plugin", "commandrun"]
timestamp: 2026-09-21T08:54:14.948463+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 5
confidence: 1
---
# Summary

The install script attempted to build a DXF QuickLook plugin for macOS in Release mode. The Xcode build failed with two errors: code signing of DXFPreview.appex and building the DXFQuickLook project. The pipeline exit code was 0 only because tail was the last command, so the run must be treated as failed until re-run without piping to get the real exit code.

## Facts
- Command: DEST="$HOME/Applications" bash scripts/install.sh 2&>1 | tail -25
- Xcode project generated from project.yml, building Release configuration
- xcodebuild warning: multiple matching destinations for "My Mac" (arm64, x86_64, Any Mac)
- Build failed: CodeSign /Users/davec/Work/spotlights/DXF/build/Build/Products/Release/DXFPreview.appex (target DXFPreview, project DXFQuickLook)
- Building project DXFQuickLook with scheme DXFQuickLook configuration Release failed (2 failures)
- xcbeautify version 3.2.1 used for output formatting
- Exit code 0 is from tail pipe, not the install script; actual run is FAILED per hint

## Concepts
- Xcode build failure
- code signing
- macOS QuickLook plugin

## Files
- `scripts/install.sh`
- `project.yml`
- `/Users/davec/Work/spotlights/DXF/build/Build/Products/Release/DXFPreview.appex`

_Importance: 5 · Confidence: 1_
