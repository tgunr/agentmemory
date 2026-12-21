---
type: CommandRun
title: Locate built BoxLocator.app artifacts in Xcode DerivedData
description: Checked build products timestamps and running xcodebuild processes
resource: agentmemory://observation/obs_mvvlk22o_ee443fffb8d4
tags: ["Xcode DerivedData", "xcodebuild", "iOS app build products", "simulator vs device builds", "commandrun"]
timestamp: 2026-10-30T23:22:01.724046+00:00
source: agentmemory
session_id: local-809603915d76a94867ca84ba378e25690ce720b560a15602b342808506964dc2
importance: 3
confidence: 1
---
# Summary

Enumerated the Xcode DerivedData directories for BoxLocator to find the newest built app bundles. The current working folder (ekzaijnxovdaxtfbdthimkicihdw) holds fresh Debug simulator and device builds from 2026-10-30, while an older folder holds a Release simulator build from 2026-10-27. No xcodebuild process was active at the time of the check, so those artifacts are stable.

## Facts
- Most recent DerivedData folder: /Users/davec/Library/Developer/Xcode/DerivedData/BoxLocator-ekzaijnxovdaxtfbdthimkicihdw
- Debug-iphonesimulator/BoxLocator.app built 2026-10-30 17:57
- Debug-iphoneos/BoxLocator.app built 2026-10-30 17:58 (newest device build)
- Older folder BoxLocator-fubaxecmzgjzymgjtybganbrmznp contains Release-iphonesimulator/BoxLocator.app from 2026-10-27 15:59
- Third folder BoxLocator-hgoqviioyvlarbhhpvbazyhjemsb listed but no Build/Products app matched
- pgrep for xcodebuild returned no output — no Xcode build currently running
- Command exit code 0

## Concepts
- Xcode DerivedData
- xcodebuild
- iOS app build products
- simulator vs device builds

## Files
- `/Users/davec/Library/Developer/Xcode/DerivedData/BoxLocator-ekzaijnxovdaxtfbdthimkicihdw/Build/Products/Debug-iphoneos/BoxLocator.app`
- `/Users/davec/Library/Developer/Xcode/DerivedData/BoxLocator-ekzaijnxovdaxtfbdthimkicihdw/Build/Products/Debug-iphonesimulator/BoxLocator.app`
- `/Users/davec/Library/Developer/Xcode/DerivedData/BoxLocator-fubaxecmzgjzymgjtybganbrmznp/Build/Products/Release-iphonesimulator/BoxLocator.app`

_Importance: 3 · Confidence: 1_
