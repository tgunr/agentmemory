---
type: CommandRun
title: List macOS app bundle resources and libraries
description: Inspecting WarpOss.app bundle contents
resource: agentmemory://observation/obs_mxos3xeh_6075a1c63f3f
tags: ["macOS app bundle", "dynamic libraries", "frameworks", ".dylib", "commandrun"]
timestamp: 2026-12-15T14:10:27.929969+00:00
source: agentmemory
session_id: local-8ac1c92c2489f843100d4d2e088f862fa0317ad277153f7e1840de6ea12a9cb5
importance: 3
confidence: 1
---
# Summary

The user executed terminal commands to inspect the contents of the WarpOss macOS application bundle. This was done to identify the location of resources and dynamic libraries/frameworks within the debug build.

## Facts
- The app bundle contains a WarpOss.icns icon file.
- A 'bundled' directory exists within the Resources folder.
- The command searched for .dylib and .framework files within the bundle.

## Concepts
- macOS app bundle
- dynamic libraries
- frameworks
- .dylib

## Files
- `~/work/OpenWarp/target/debug/bundle/osx/WarpOss.app/Contents/Resources/WarpOss.icns`

_Importance: 3 · Confidence: 1_
