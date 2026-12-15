---
type: CommandRun
title: Rename project from DXF to CAD in project.yml
description: Bulk string replacement in configuration file
resource: agentmemory://observation/obs_mw9gwzui_cb4df65909df
tags: ["project rebranding", "xcodegen", "xcodebuild", "configuration management", "commandrun"]
timestamp: 2026-11-09T16:20:53.749976+00:00
source: agentmemory
session_id: local-1f28301d1d21594964207a1d5d9d73553a3bf4f15d6662387568057a6f54f82b
importance: 5
confidence: 1
---
# Summary

The project configuration was updated to rename the product from 'DXF' to 'CAD' across multiple identifier fields in project.yml. This change rebrands the application's display names and product name.

## Facts
- Replaced 'DXF Quick Look' with 'CAD Quick Look' in PRODUCT_NAME
- Updated CFBundleName and CFBundleDisplayName for Quick Look, Thumbnail, and Preview variants
- xcodegen located at /opt/homebrew/bin/xcodegen
- xcodebuild located at /usr/bin/xcodebuild

## Concepts
- project rebranding
- xcodegen
- xcodebuild
- configuration management

## Files
- `/Users/davec/Desktop/DXF/QuickLook/project.yml`

_Importance: 5 · Confidence: 1_
