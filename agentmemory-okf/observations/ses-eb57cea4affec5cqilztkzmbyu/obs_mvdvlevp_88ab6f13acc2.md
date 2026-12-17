---
type: CommandRun
title: Configure iOS Simulator and capture splash screen
description: Setting simulator status bar, terminating app, and taking a screenshot
resource: agentmemory://observation/obs_mvdvlevp_88ab6f13acc2
tags: ["iOS Simulator automation", "xcrun simctl", "status bar override", "image processing", "commandrun"]
timestamp: 2026-10-18T13:43:09.967Z
source: agentmemory
session_id: ses_eb57cea4affec5cqILztKZmbYu
importance: 3
confidence: 1
---
# Summary

The command configures a specific iOS simulator state to ensure a consistent environment for testing. It then terminates the current app instance, captures a screenshot of the home state, and generates a small preview version for verification.

## Facts
- Simulator ID: F8299FDB-CE86-4647-881D-7BDAA98C66B2
- Target Bundle ID: net.polymicro.BoxTap
- Status bar overridden to 9:41, wifi active (3 bars), cellular active (4 bars), battery 100%
- Screenshot saved to /tmp/splash-home.png and resized to /tmp/splash-home-small.png using sips

## Concepts
- iOS Simulator automation
- xcrun simctl
- status bar override
- image processing

## Files
- `/tmp/splash-home.png`
- `/tmp/splash-home-small.png`

_Importance: 3 · Confidence: 1_
