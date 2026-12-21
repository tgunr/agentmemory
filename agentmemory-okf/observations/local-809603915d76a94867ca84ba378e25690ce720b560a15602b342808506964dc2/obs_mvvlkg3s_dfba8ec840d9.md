---
type: FileRead
title: Inspect itemLabel renderer in CodeImage.swift
description: Read lines 383-449 of static func itemLabel(...)
resource: agentmemory://observation/obs_mvvlkg3s_dfba8ec840d9
tags: ["Swift", "UIKit image rendering", "UIImage", "UIFont font fitting", "NSMutableParagraphStyle", "boundingRect text measurement", "auto-shrinking text layout", "CodeImage", "fileread"]
timestamp: 2026-10-30T23:22:19.909856+00:00
source: agentmemory
session_id: local-809603915d76a94867ca84ba378e25690ce720b560a15602b342808506964dc2
importance: 3
confidence: 1
---
# Summary

Grepped the itemLabel function in BoxLocator/CodeImage.swift to understand how label images are laid out for symbol, title, tags, and code. The function computes printable-area insets and margins (with a special narrower margin for linear symbols), then uses nested paragraph/measure/fitted helpers to auto-shrink fonts down to 7pt so text fits within a height cap. This documents the label rendering pipeline used for code images.

## Facts
- File: BoxLocator/CodeImage.swift; `static func itemLabel` starts at line 383.
- Signature: symbol: UIImage?, title: String, tags: String, code: String, width: CGFloat = 567, height: CGFloat? = nil, printableWidth: CGFloat? = nil -> UIImage.
- Layout math: canvasWidth = max(60, width); printable = min(canvasWidth, max(20, printableWidth ?? canvasWidth)); sideInset = (canvasWidth - printable) / 2.
- Symbol aspect = height / max(width, 1); isLinear = symbol != nil && aspect < 0.55, choosing a smaller margin (0.035 vs 0.05 of printable, min 4).
- contentX = sideInset + margin; contentWidth = max(20, printable - margin * 2); gap = max(2, margin * 0.45).
- title/tags/code are trimmed of whitespace and newlines before use.
- Inner helpers: `paragraph(_ alignment:, _ lineBreak:)`, `measure(_ text:, font:, width:, lineBreak:)` using NSString.boundingRect with .usesLineFragmentOrigin/.usesFontLeading and ceil, and `fitted(_ text:, width:, maxSize:, cap:, weight:, mono:, lineBreak:)` that shrinks font size from cap down to a floor of 7pt while measured height > cap.
- `fitted` uses monospacedSystemFont when mono == true, otherwise systemFont; default lineBreak is .byWordWrapping.
- A local `struct Band { let text: String; let font: UIFont; ... }` begins at line 441 (output truncated by head -90).

## Concepts
- Swift
- UIKit image rendering
- UIImage
- UIFont font fitting
- NSMutableParagraphStyle
- boundingRect text measurement
- auto-shrinking text layout
- CodeImage

## Files
- `BoxLocator/CodeImage.swift`

_Importance: 3 · Confidence: 1_
