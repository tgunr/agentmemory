---
type: CommandRun
title: Inspected macOS app bundle build script bundle.sh
description: Ran wc and grep on app/scripts/bundle.sh in the Freefall project
resource: agentmemory://observation/obs_mxw1xcjj_21c5fe14954c
tags: ["macOS app bundle", "shell script build automation", "app packaging", "commandrun"]
timestamp: 2026-12-20T16:19:40.351337+00:00
source: agentmemory
session_id: local-8a11112dc285cc470846ba21763d715ff5fbd0babcca6a98c6a52ba34643e614
importance: 4
confidence: 1
---
# Summary

Examined the bundle.sh build script to understand how the Freefall macOS application bundle is constructed. The script creates standard macOS bundle directory structures, copies resources like icons and model configuration, and invokes a make_app function to assemble both Freefall and FixtureApp bundles. This reveals the app packaging and resource deployment pattern used in the project.

## Facts
- bundle.sh is 156 lines long
- Line 111 creates Contents/MacOS and Contents/Resources directories inside the app bundle
- Line 115 copies the app icon into Contents/Resources
- Line 120 copies model_picks.json into Contents/Resources
- Line 133 builds the Freefall app bundle with Info.plist, entitlements, and AppIcon.icns
- Line 134 builds the FixtureApp bundle with its own plist and entitlements

## Concepts
- macOS app bundle
- shell script build automation
- app packaging

## Files
- `app/scripts/bundle.sh`

_Importance: 4 · Confidence: 1_
