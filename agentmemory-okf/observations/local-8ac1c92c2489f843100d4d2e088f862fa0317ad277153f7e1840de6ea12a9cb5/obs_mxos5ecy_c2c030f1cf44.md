---
type: FileRead
title: Examine macOS bundling script
description: Reading script/macos/run to understand build process
resource: agentmemory://observation/obs_mxos5ecy_c2c030f1cf44
tags: ["macOS app bundling", "cargo bundle", "code signing", "shell scripting", "feature flags", "fileread"]
timestamp: 2026-12-15T14:11:36.562935+00:00
source: agentmemory
session_id: local-8ac1c92c2489f843100d4d2e088f862fa0317ad277153f7e1840de6ea12a9cb5
importance: 5
confidence: 1
---
# Summary

The user inspected a segment of the macOS run script to understand how the application is bundled, signed, and launched. This reveals the build pipeline for macOS, including feature-flagged resource inclusion and code signing steps.

## Facts
- The script handles bundling the Warp application using cargo bundle.
- It supports different channels (local vs oss) which determine the app bundle name (WarpLocal.app vs WarpOss.app).
- Conditional logic handles features like cocoa_sentry, heap_usage_tracking (pprof), and warp_control_cli.
- The process includes setting RPATH, updating Info.plist, preparing resources, compiling icons, and code signing with Apple Development certificates.
- It uses launchd or /usr/bin/open to launch the application after bundling.

## Concepts
- macOS app bundling
- cargo bundle
- code signing
- shell scripting
- feature flags

## Files
- `script/macos/run`

_Importance: 5 · Confidence: 1_
