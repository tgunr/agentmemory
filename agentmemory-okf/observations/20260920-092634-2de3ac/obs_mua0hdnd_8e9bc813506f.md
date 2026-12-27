---
type: discovery
title: macOS Quick Look extensions enumerated via pluginkit and lsregister
description: Terminal command listing installed QL thumbnail and preview extensions on the system
resource: agentmemory://observation/obs_mua0hdnd_8e9bc813506f
tags: ["Quick Look extensions", "macOS pluginkit", "lsregister LaunchServices", "拡張機能", "discovery"]
timestamp: 2026-09-20T16:09:12.790642+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to enumerate Quick Look extensions on macOS using pluginkit and lsregister. The output reveals numerous third-party and system QL extensions for thumbnail generation and preview, useful for understanding available preview capabilities or investigating extension behavior.

## Facts
- pluginkit -m output lists 20 Quick Look-related extensions including Diagram, GarageBand, Gapplin SVG, QLVideo, Safari, CleanShot, Affinity, SourceCodeSyntaxHighlight, and others
- lsregister dump shows system Quick Look thumbnail extension ClippingsExtension at /System/Library/ExtensionKit/Extensions/ClippingsThumbnailExtension.appex with EXAppExtensionAttributes for com.apple.quicklook.thumbnail.secure
- ClippingsExtension supports content types com.apple.finder.pictclipping and com.apple.finder.textclipping with QLSupportedConcurrencyLevel = low
- Command used timeout of 180 seconds and grep filtered for quicklook|thumbnail|preview patterns

## Concepts
- Quick Look extensions
- macOS pluginkit
- lsregister LaunchServices
- 拡張機能

## Files
- `/System/Library/ExtensionKit/Extensions/ClippingsThumbnailExtension.appex`
- `/System/Library/Frameworks/CoreServices.framework/Frameworks/LaunchServices.framework/Support/lsregister`

_Importance: 4 · Confidence: 1_
