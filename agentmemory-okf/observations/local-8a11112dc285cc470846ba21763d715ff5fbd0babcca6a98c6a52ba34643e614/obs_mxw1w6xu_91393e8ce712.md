---
type: CommandRun
title: Inspected Freefall.app bundle defaults via terminal
description: Terminal command extracted CFBundleIdentifier and read user defaults for provider/model config
resource: agentmemory://observation/obs_mxw1w6xu_91393e8ce712
tags: ["macOS user defaults", "plutil", "CFBundleIdentifier", "Kilo provider", "Freefall app configuration", "commandrun"]
timestamp: 2026-12-20T16:18:46.434490+00:00
source: agentmemory
session_id: local-8a11112dc285cc470846ba21763d715ff5fbd0babcca6a98c6a52ba34643e614
importance: 4
confidence: 1
---
# Summary

A terminal command extracted the bundle identifier from Freefall.app's Info.plist and read its user defaults, revealing the app is configured with the Kilo provider and model kilo-auto/efficient. This surfaces the app's AI backend configuration.

## Facts
- Bundle identifier: ai.freefall.app
- Configured model: kilo-auto/efficient
- Configured provider: Kilo
- providerPickedForMe: 0
- Command parsed /Applications/Freefall.app/Contents/Info.plist with plutil and queried defaults
- Exit code 0, no error, duration 609 ms

## Concepts
- macOS user defaults
- plutil
- CFBundleIdentifier
- Kilo provider
- Freefall app configuration

## Files
- `/Applications/Freefall.app/Contents/Info.plist`

_Importance: 4 · Confidence: 1_
