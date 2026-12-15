---
type: CommandRun
title: Automated iOS Simulator Deployment and Splash Screen Capture
description: Executing deployment script for BoxTap application
resource: agentmemory://observation/obs_mvcwer09_052fb700ecae
tags: ["iOS Simulator automation", "xcrun simctl", "UI testing", "splash screen validation", "commandrun"]
timestamp: 2026-10-17T21:18:12.503Z
source: agentmemory
session_id: ses_eb57cea4affec5cqILztKZmbYu
importance: 5
confidence: 1
---
# Summary

The command automates the process of booting a specific iOS simulator, installing the built application, and capturing time-series screenshots. This is likely used for verifying the splash screen or initial app loading states during development.

## Facts
- Identifies available iPhone 17 simulator via xcrun simctl
- Locates BoxLocator.app in Xcode DerivedData
- Installs app on simulator and launches net.polymicro.BoxTap
- Captures a sequence of three screenshots (/tmp/splash_1.png, etc.) to monitor startup/splash sequence

## Concepts
- iOS Simulator automation
- xcrun simctl
- UI testing
- splash screen validation

## Files
- `/tmp/splash_1.png`
- `/tmp/splash_2.png`
- `/tmp/splash_3.png`

_Importance: 5 · Confidence: 1_
