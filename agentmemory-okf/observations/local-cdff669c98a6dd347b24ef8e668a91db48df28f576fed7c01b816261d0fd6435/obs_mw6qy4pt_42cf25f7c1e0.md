---
type: file_write
title: Wrote Swift diagnostic script to inspect Quick Look extension
description: Tool: write_file — created /tmp/checkext.swift
resource: agentmemory://observation/obs_mw6qy4pt_42cf25f7c1e0
tags: ["Swift", "dlopen / dynamic loading", "Objective-C runtime (NSClassFromString, class_getSuperclass)", "Quick Look preview extension (QLPreviewProvider)", "macOS app extension debugging", "file_write"]
timestamp: 2026-11-07T18:38:24.350222+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 5
confidence: 1
---
# Summary

A Swift diagnostic script was written to /tmp/checkext.swift to debug a macOS Quick Look extension. It dynamically loads the DXFPreview.appex bundle with dlopen, walks the Objective-C superclass chain of the preview provider class, and verifies whether it implements QLPreviewProvider and the expected preview selectors. This matters for troubleshooting why a Quick Look extension fails to load or register in Preview/Finder.

## Facts
- Wrote 1435 bytes to /tmp/checkext.swift (resolved: /private/tmp/checkext.swift)
- Script uses dlopen(RTLD_NOW) to load DXFPreview.appex Mach-O bundle
- Introspects DXFPreview.DXFPreviewProvider / DXFPreviewProvider via NSClassFromString and class_getSuperclass
- Checks conformance to QLPreviewProvider and response to providePreviewForFileRequest:completionHandler: and preparePreviewOfSearchableItemWithIdentifier:queryString:completionHandler:
- Lint skipped: no linter for .swift files; verification passed

## Concepts
- Swift
- dlopen / dynamic loading
- Objective-C runtime (NSClassFromString, class_getSuperclass)
- Quick Look preview extension (QLPreviewProvider)
- macOS app extension debugging

## Files
- `/private/tmp/checkext.swift`

_Importance: 5 · Confidence: 1_
