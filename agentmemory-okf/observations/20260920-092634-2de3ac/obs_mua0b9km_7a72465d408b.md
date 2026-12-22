---
type: file_edit
title: QuickLook preview extension patch failed to apply
description: Attempted project.yml edit for DXFPreview QuickLook extension
resource: agentmemory://observation/obs_mua0b9km_7a72465d408b
tags: ["XcodeGen project.yml", "QuickLook preview extension", "Info.plist NSExtension attributes", "framework dependency", "file_edit"]
timestamp: 2026-09-20T16:04:27.571564+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 4
confidence: 1
---
# Summary

A patch to project.yml tried to add a QuickLookUI framework dependency to the DXFPreview extension and remove QLThumbnailMinimumDimension from its Info.plist settings. The patch failed because the current file content differed from old_string. The file warning indicates an external modification since the last read, so the file must be re-read before editing.

## Facts
- Patch target: /Users/davec/Work/spotlights/DXF/project.yml; attempted modification of the DXFPreview section.
- Intended change: add a dependencies entry for framework QuickLookUI and remove QLThumbnailMinimumDimension: 0 from NSExtensionAttributes while keeping QLIsDataBasedPreview and QLSupportsSearchableItems false and both com.autodesk.mac.dxf and com.autodesk.dxf content types.
- Patch failed with error: Could not find a match for old_string in the file.
- Suggested current DXFPreview section at lines 103-123 has NSExtensionPointIdentifier before NSExtensionPrincipalClass; principal class is $(PRODUCT_MODULE_NAME).DXFPreviewProvider; QLSupportedContentTypes lists only com.autodesk.dxf; the requested QuickLookUI dependency and requested keys are not present in that snippet.
- Tool warning: project.yml was modified since last read, likely by external edit or an unrecorded writer; re-read before writing.

## Concepts
- XcodeGen project.yml
- QuickLook preview extension
- Info.plist NSExtension attributes
- framework dependency

## Files
- `/Users/davec/Work/spotlights/DXF/project.yml`

_Importance: 4 · Confidence: 1_
