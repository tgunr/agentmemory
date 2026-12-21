---
type: file_edit
title: Renamed APP_NAME and added SRC variable in install.sh
description: patch applied to /Users/davec/Desktop/DXF/scripts/install.sh
resource: agentmemory://observation/obs_mw9pryw9_3e26d5c9ddee
tags: ["shell script", "install script", "QuickLook app bundling", "file_edit"]
timestamp: 2026-11-09T20:28:55.782801+00:00
source: agentmemory
session_id: local-e9faad17b851415562080c7ac786bbf23870d766696441da958c3ce6b4883667
importance: 5
confidence: 1
---
# Summary

The install.sh script was patched to introduce a SRC variable pointing to the QuickLook directory and to rename the application bundle from "DXF Quick Look.app" to "CAD Quick Look.app", with a comment noting the name must match PRODUCT_NAME in the project.yml. This aligns the install script with the renamed QuickLook target.

## Facts
- Added SRC="$ROOT/QuickLook" variable definition
- Changed APP_NAME from "DXF Quick Look.app" to "CAD Quick Look.app"
- Added comment: "Must match PRODUCT_NAME in QuickLook/project.yml."
- Patch succeeded; lint skipped because no linter exists for .sh files

## Concepts
- shell script
- install script
- QuickLook app bundling

## Files
- `/Users/davec/Desktop/DXF/scripts/install.sh`

_Importance: 5 · Confidence: 1_
