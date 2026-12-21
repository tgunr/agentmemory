---
type: CommandRun
title: Inspected MakerLook.app Info.plist for permissions and file associations
description: Ran plutil with grep filter targeting usage descriptions, Quick Look, extensions, and plug-ins
resource: agentmemory://observation/obs_mucwajtp_3c30c50ca99f
tags: ["macOS Info.plist inspection", "plutil", "app bundle metadata", "file type associations", "Uniform Type Identifiers (UTI)", "LSApplicationCategoryType", "CFBundleTypeExtensions", "commandrun"]
timestamp: 2026-09-22T16:35:14.266701+00:00
source: agentmemory
session_id: 20260922_113321_8251bd
importance: 5
confidence: 1
---
# Summary

Inspected the Info.plist of MakerLook.app to catalog declared macOS capabilities, file type associations, and permission usage descriptions. The app registers under the graphics-design category and declares multiple CFBundleTypeExtensions and public.filename-extension entries, indicating it handles specific file types. None of the common restricted permission keys (camera, microphone, contacts, reminders, calendars, photo library) were present in the filtered output.

## Facts
- Command: plutil -p /Applications/MakerLook.app/Contents/Info.plist 2>/dev/null | grep -i -E "LSApplicationCategoryType|NS...UsageDescription|Quick Look|Extension|PlugIns|QL"
- LSApplicationCategoryType = public.app-category.graphics-design
- Output contains multiple CFBundleTypeExtensions entries
- Output contains multiple public.filename-extension entries
- No NSMicrophoneUsageDescription, NSCameraUsageDescription, NSContactsUsageDescription, or other restricted usage keys appeared in filtered results
- Exit code: 0

## Concepts
- macOS Info.plist inspection
- plutil
- app bundle metadata
- file type associations
- Uniform Type Identifiers (UTI)
- LSApplicationCategoryType
- CFBundleTypeExtensions

## Files
- `/Applications/MakerLook.app/Contents/Info.plist`

_Importance: 5 · Confidence: 1_
