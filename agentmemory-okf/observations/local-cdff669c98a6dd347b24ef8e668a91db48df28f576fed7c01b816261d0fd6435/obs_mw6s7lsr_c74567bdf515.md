---
type: CommandRun
title: Swift typecheck probe reveals QLPreviewReply closure returns Void
description: Testing QLPreviewReply(contextSize:isBitmap:) initializer signature on macOS 14.0
resource: agentmemory://observation/obs_mw6s7lsr_c74567bdf515
tags: ["QuickLook QLPreviewReply", "Swift typecheck", "CGContext drawing callback", "commandrun"]
timestamp: 2026-11-07T19:13:46.007463+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 5
confidence: 1
---
# Summary

A Swift probe was typechecked to determine the completion handler signature of QLPreviewReply's bitmap initializer. The compiler rejected a closure returning Bool, reporting the contextual type is Void. This means the drawing callback must perform drawing and return nothing, signaling completion by other means.

## Facts
- Command created /tmp/probe.swift and ran swiftc -typecheck against macOS 14.0 SDK with a bridging header from /Users/davec/Desktop/DXF/QuickLook/PreviewExtension/DXFPreview-Bridging-Header.h
- Error: declared closure result 'Bool' is incompatible with contextual type 'Void' at /tmp/probe.swift:4:131
- The closure signature for QLPreviewReply(contextSize:isBitmap:) is (CGContext, QLPreviewReply) -> Void, not returning Bool
- Exit code shown as RC=0 because it reflects the echo/head pipeline, not swiftc

## Concepts
- QuickLook QLPreviewReply
- Swift typecheck
- CGContext drawing callback

## Files
- `/tmp/probe.swift`
- `/Users/davec/Desktop/DXF/QuickLook/PreviewExtension/DXFPreview-Bridging-Header.h`

_Importance: 5 · Confidence: 1_
