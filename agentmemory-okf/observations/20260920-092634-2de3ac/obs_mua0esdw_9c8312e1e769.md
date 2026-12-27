---
type: CommandRun
title: macOS QuickLook framework headers exploration
description: Listed QuickLook and QuickLookUI headers via xcrun SDK path
resource: agentmemory://observation/obs_mua0esdw_9c8312e1e769
tags: ["macOS QuickLook framework", "QLPreviewProvider", "Objective-C framework headers", "commandrun"]
timestamp: 2026-09-20T16:07:11.922226+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 4
confidence: 1
---
# Summary

Explored the macOS SDK to inventory QuickLook framework Objective-C headers, confirming available APIs for preview generation and thumbnailing. The header listing succeeded but QLPreviewProvider.h contents were not returned, suggesting the file may be empty or the cat produced no output.

## Facts
- SDK path obtained via xcrun --sdk macosx --show-sdk-path
- QuickLook.framework headers include QLBase.h, QLGenerator.h, QLThumbnail.h, QLThumbnailImage.h, QuickLook.h, QLFilePreviewRequest.h, QLPreviewingController.h, QLPreviewItem.h, QLPreviewPanel.h, QLPreviewProvider.h, QLPreviewReply.h, QLPreviewView.h
- QuickLookUI.framework headers include QuickLookUI.apinotes and QuickLookUI.h
- QLPreviewProvider.h header content was not displayed (empty output after header marker)
- Command exited with code 0, no errors

## Concepts
- macOS QuickLook framework
- QLPreviewProvider
- Objective-C framework headers

## Files
- `$SDK/System/Library/Frameworks/QuickLook.framework/Headers/`
- `$SDK/System/Library/Frameworks/QuickLookUI.framework/Versions/A/Headers/`

_Importance: 4 · Confidence: 1_
