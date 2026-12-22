---
type: CommandRun
title: SSH command read PopClip preferences and extensions on pro.local
description: Terminal command via SSH task_id 7df0dabc-304a-4671-8af9-f55040d946ca
resource: agentmemory://observation/obs_mxuejz56_ee593f188bb3
tags: ["PopClip", "macOS defaults", "SSH remote execution", "plist configuration", "エクステンション管理", "commandrun"]
timestamp: 2026-12-19T12:37:39.114254+00:00
source: agentmemory
session_id: local-8e65b7d7d5d32fc93a69685b20cbc89acce166bd3b6992a042d2c5774fc0793d
importance: 5
confidence: 1
---
# Summary

A remote SSH command on pro.local inspected PopClip's macOS defaults and Extensions.plist, then restarted the process by killing PID 8738. The output confirms PopClip v6285 is configured with iCloud sync, dark popups, several built-in and third-party extensions (including Raycast, Iconify, and an ask-perplexity extension), and presearch as the built-in search engine. No errors occurred.

## Facts
- Executed `timeout 60 ssh pro.local 'defaults read com.pilotmoon.popclip ...'` with exit code 0 and no error.
- PopClip LastRunVersion=6285 on LastRunOSVersion="26.1.0"; UsageCount=6030; EnableICloudSync=1; ShowInMenuBar=1; PopupColor=dark.
- CombinedItemOrder includes copy, cut, paste, openlink, search, revealfile, lookup, ext-com.pilotmoon.popclip.extension.iconify, ext-com.pilotmoon.popclip.extension.raycast, ext-autoid.autoname.ask-perplexity.y5i3eorn.popclipext, openmail.
- builtin-search template set to https://presearch.com/search?q=***; AppInstallId=4b486c98-5b4e-4061-9cb8-60e0d5b92869.
- Command killed PID 8738, slept 3 seconds, then pgrep -l PopClip returned "3".
- Grepped ~/Library/Application Support/PopClip/Extensions/Extensions.plist for Hermes context and counted "Extension Identifier" occurrences.

## Concepts
- PopClip
- macOS defaults
- SSH remote execution
- plist configuration
- エクステンション管理

## Files
- `~/Library/Application Support/PopClip/Extensions/Extensions.plist`
- `com.pilotmoon.popclip defaults domain`

_Importance: 5 · Confidence: 1_
