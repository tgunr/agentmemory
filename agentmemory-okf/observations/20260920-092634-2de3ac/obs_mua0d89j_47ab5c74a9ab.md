---
type: CommandRun
title: Inspected QuickLookUI framework modulemap structure
description: Used xcrun to locate macOS SDK and examine QuickLookUI.modulemap
resource: agentmemory://observation/obs_mua0d89j_47ab5c74a9ab
tags: ["module.modulemap", "QuickLookUI framework", "umbrella header", "Clang modules", "commandrun"]
timestamp: 2026-09-20T16:05:59.189329+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the QuickLookUI framework's module system by locating the macOS SDK via xcrun and reading its module.modulemap. The modulemap uses an umbrella header with wildcard exports, and no other modulemap files exist in the framework. This matters for understanding how QuickLookUI headers are exposed as Clang modules in macOS development.

## Facts
- Command used `xcrun --sdk macosx --show-sdk-path` to find the macOS SDK path
- QuickLookUI.framework/Modules contains only module.modulemap
- module.modulemap declares: `umbrella header "QuickLookUI.h"`, `export *`, `module * { export * }`
- No additional modulemap files found in QuickLookUI.framework or QuickLook.framework

## Concepts
- module.modulemap
- QuickLookUI framework
- umbrella header
- Clang modules

## Files
- `$SDK/System/Library/Frameworks/QuickLookUI.framework/Modules/module.modulemap`

_Importance: 5 · Confidence: 1_
