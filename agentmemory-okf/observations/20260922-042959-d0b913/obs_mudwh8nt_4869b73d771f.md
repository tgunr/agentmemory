---
type: Search
title: Search found 3 export statements in macOS bundle script
description: Searched for exported environment variables in bundle script
resource: agentmemory://observation/obs_mudwh8nt_4869b73d771f
tags: ["shell script exports", "environment variables", "macOS app bundling", "search"]
timestamp: 2026-09-23T09:28:12.566660+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

A search_files operation identified three export statements in the macOS bundle script. These exports configure the macOS deployment target and Warp application paths including scheme name and Info.plist location. This indicates environment variable setup for building or bundling the macOS application.

## Facts
- 3 matches found for export pattern in /Users/davec/Work/openwarp/script/macos/bundle
- Line 55: export MACOSX_DEPLOYMENT_TARGET="10.14"
- Line 582:  export WARP_SCHEME_NAME
- Line 583:  export WARP_PLIST_PATH="$BUNDLE_DIR/$WARP_APP_NAME.app/Contents/Info.plist"

## Concepts
- shell script exports
- environment variables
- macOS app bundling

## Files
- `/Users/davec/Work/openwarp/script/macos/bundle`

_Importance: 4 · Confidence: 1_
