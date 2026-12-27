---
type: CommandRun
title: DXFPreview app-extension defined in project.yml
description: Terminal grep on project.yml lines 100-106
resource: agentmemory://observation/obs_mua0f8ce_074a50f1b3a8
tags: ["project.yml", "app-extension", "macOS", "commandrun"]
timestamp: 2026-09-20T16:07:32.603671+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 4
confidence: 1
---
# Summary

A terminal grep command located the DXFPreview entry in project.yml at line 100, revealing it is a macOS app-extension with sources in PreviewExtension and Shared directories, plus a dependencies block. This matters because it documents an app extension target configuration within the project manifest.

## Facts
- Command: grep -n -A 6 "DXFPreview:" project.yml | head -20
- Line 100: DXFPreview: key starts at line 100 in project.yml
- Extension type: app-extension, platform: macOS
- Sources: PreviewExtension and Shared paths
- Dependencies section begins at line 106

## Concepts
- project.yml
- app-extension
- macOS

## Files
- `project.yml`

_Importance: 4 · Confidence: 1_
