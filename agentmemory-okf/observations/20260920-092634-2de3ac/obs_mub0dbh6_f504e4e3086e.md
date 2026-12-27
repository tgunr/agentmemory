---
type: FileRead
title: scripts/install.sh - DXF Quick Look build and install script
description: Shell script for building and installing macOS Quick Look extensions
resource: agentmemory://observation/obs_mub0dbh6_f504e4e3086e
tags: ["bash script", "xcodebuild", "xcodegen", "macOS Quick Look", "LaunchServices", "pluginkit", "app extension installation", "UTI registration", "fileread"]
timestamp: 2026-09-21T08:53:49.525239+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 3
confidence: 1
---
# Summary

Read the install.sh script that automates generating an Xcode project, building the DXF Quick Look app, installing it to a configurable destination, registering UTIs and app extensions with LaunchServices/PluginKit, and refreshing the Quick Look cache. Environment variables DEST and CONFIG override the default install path and build configuration.

## Facts
- Builds DXFQuickLook.xcodeproj via xcodegen, then builds with xcodebuild using scheme DXFQuickLook and derivedDataPath build
- Installs DXF Quick Look.app to $DEST (default $HOME/Applications), build configuration via CONFIG (default Release)
- Registers app with LaunchServices using lsregister -f and app extensions DXFThumbnail/DXFPreview via pluginkit -a
- Resets Quick Look cache with qlmanage -r and qlmanage -r cache, then kills quicklookd
- Prints verification commands using pluginkit -m -v for preview/thumbnail and qlmanage -t/-p on Fixtures/Sample.dxf

## Concepts
- bash script
- xcodebuild
- xcodegen
- macOS Quick Look
- LaunchServices
- pluginkit
- app extension installation
- UTI registration

## Files
- `scripts/install.sh`

_Importance: 3 · Confidence: 1_
