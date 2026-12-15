---
type: CommandRun
title: Build and Deploy BoxLocator to iOS Simulator
description: Automated build, install, and screenshot capture via xcodebuild and simctl
resource: agentmemory://observation/obs_mvcwlfm4_b024909204a6
tags: ["xcodebuild", "iOS Simulator", "simctl", "CI/CD automation", "ImageMagick", "commandrun"]
timestamp: 2026-10-17T21:23:24.360Z
source: agentmemory
session_id: ses_eb57cea4affec5cqILztKZmbYu
importance: 5
confidence: 1
---
# Summary

The command attempts to build the BoxLocator project for the iOS simulator, installs the resulting app on a specific device, launches it, and captures a cropped screenshot. This is part of an automated visual verification or testing workflow.

## Facts
- Project: BoxTap/BoxLocator.xcodeproj
- Scheme: BoxLocator
- Destination: iPhone 17 Simulator
- Bundle ID: net.polymicro.BoxTap
- Uses ImageMagick to crop and resize screenshot for processing

## Concepts
- xcodebuild
- iOS Simulator
- simctl
- CI/CD automation
- ImageMagick

## Files
- `BoxTap/BoxLocator.xcodeproj`

_Importance: 5 · Confidence: 1_
