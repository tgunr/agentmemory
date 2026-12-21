---
type: CommandRun
title: Inspected macOS QuickLook generators for extension attributes
description: Ran find + plutil on /System/Library/QuickLook to list .qlgenerator bundles and their NSExtensionAttributes
resource: agentmemory://observation/obs_mucwewxz_611b3e108368
tags: ["QuickLook generators", "qlgenerator", "Info.plist", "NSExtensionAttributes", "macOS system frameworks", "commandrun"]
timestamp: 2026-09-22T16:38:37.892000+00:00
source: agentmemory
session_id: 20260922_113321_8251bd
importance: 3
confidence: 1
---
# Summary

Executed a terminal command to enumerate system QuickLook generators and inspect their Info.plist NSExtensionAttributes. Five qlgenerator bundles were discovered, but none displayed NSExtensionAttributes content, suggesting either the key is absent or the plutil/grep chain returned empty. This is reconnaissance of macOS system QuickLook plug-ins.

## Facts
- Command searched /System/Library/QuickLook for *.qlgenerator with maxdepth 1
- Found 5 generators: Web.qlgenerator, iWork.qlgenerator, Clippings.qlgenerator, Package.qlgenerator, Image.qlgenerator
- plutil -p grep for NSExtensionAttributes produced no visible output for any generator
- Command exited with code 0 and no error

## Concepts
- QuickLook generators
- qlgenerator
- Info.plist
- NSExtensionAttributes
- macOS system frameworks

## Files
- `/System/Library/QuickLook/Web.qlgenerator`
- `/System/Library/QuickLook/iWork.qlgenerator`
- `/System/Library/QuickLook/Clippings.qlgenerator`
- `/System/Library/QuickLook/Package.qlgenerator`
- `/System/Library/QuickLook/Image.qlgenerator`

_Importance: 3 · Confidence: 1_
