---
type: file_edit
title: Enable QLIsDataBasedPreview in project.yml
description: Patch changed QLIsDataBasedPreview from false to true in NSExtensionAttributes
resource: agentmemory://observation/obs_mw6rlxqd_accadb2fe009
tags: ["Quick Look extension", "NSExtensionAttributes", "QLIsDataBasedPreview", "Info.plist configuration", "file_edit"]
timestamp: 2026-11-07T18:56:55.042598+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 5
confidence: 1
---
# Summary

A patch edit toggled QLIsDataBasedPreview from false to true in the NSExtensionAttributes section of project.yml. This configures the DXFPreviewProvider Quick Look extension as a data-based preview, affecting how macOS renders DXF file previews. The edit applied cleanly with no lint errors.

## Facts
- File modified: /Users/davec/Desktop/DXF/project.yml
- Changed QLIsDataBasedPreview from false to true at line 127
- Context: NSExtensionPointIdentifier is com.apple.quicklook.preview, principal class is DXFPreviewProvider
- Patch succeeded with lint status ok

## Concepts
- Quick Look extension
- NSExtensionAttributes
- QLIsDataBasedPreview
- Info.plist configuration

## Files
- `/Users/davec/Desktop/DXF/project.yml`

_Importance: 5 · Confidence: 1_
