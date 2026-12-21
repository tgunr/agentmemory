---
type: Search
title: Search Xcode project metadata for copyright/organization strings
description: grep across BoxLocator project.pbxproj and Info.plist files for NSHumanReadableCopyright, ORGANIZATIONNAME, "Dave Carlton", and "2026 Dave"
resource: agentmemory://observation/obs_mvct6xnr_dc98d50adc8b
tags: ["Xcode project metadata", "Info.plist copyright", "organization name", "NSHumanReadableCopyright", "search"]
timestamp: 2026-10-17T19:48:09.061Z
source: agentmemory
session_id: ses_eb57cea4affec5cqILztKZmbYu
importance: 2
confidence: 1
---
# Summary

A metadata search was run to locate existing copyright and organization-name strings in the BoxLocator Xcode project. The results would reveal current author/copyright values to match or update. This is a routine configuration discovery step.

## Facts
- Command ran grep -rn -i for patterns NSHumanReadableCopyright, ORGANIZATIONNAME, "Dave Carlton", "2026 Dave" within /Users/davec/Desktop/BoxTap
- Searched files: BoxTap/BoxLocator.xcodeproj/project.pbxproj, BoxTap/BoxLocator/*/Info.plist, BoxTap/BoxLocator/BoxLocator/Info.plist
- Output was piped through head -20; stderr suppressed to /dev/null; "---done---" printed after the search

## Concepts
- Xcode project metadata
- Info.plist copyright
- organization name
- NSHumanReadableCopyright

## Files
- `/Users/davec/Desktop/BoxTap/BoxLocator.xcodeproj/project.pbxproj`
- `/Users/davec/Desktop/BoxTap/BoxLocator/*/Info.plist`
- `/Users/davec/Desktop/BoxTap/BoxLocator/BoxLocator/Info.plist`

_Importance: 2 · Confidence: 1_
