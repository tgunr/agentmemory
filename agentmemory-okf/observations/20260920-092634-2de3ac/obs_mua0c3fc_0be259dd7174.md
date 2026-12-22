---
type: Error
title: Patch failed on project.yml: old_string not found
description: Attempted to add com.autodesk.mac.dxf to QLSupportedContentTypes in project.yml but content didn't match
resource: agentmemory://observation/obs_mua0c3fc_0be259dd7174
tags: ["project.yml patch failure", "Xcode project configuration", "QuickLook content types", "macOS app extension configuration", "error"]
timestamp: 2026-09-20T16:05:06.259827+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 5
confidence: 1
---
# Summary

A patch operation on project.yml failed because the provided old_string did not match the actual file content. The intent was to add com.autodesk.mac.dxf alongside com.autodesk.dxf in QLSupportedContentTypes for both thumbnail and preview extensions. This is the third failed attempt, so retrying the same variation is discouraged; the file should be re-read to verify current content before patching again.

## Facts
- Tool: patch on /Users/davec/Work/spotlights/DXF/project.yml
- Failure #3 patching project.yml
- old_string referenced QLSupportedContentTypes with only com.autodesk.dxf (missing com.autodesk.mac.dxf)
- Current file shows DXFThumbnail and DXFPreview sections each have QLSupportedContentTypes with only - com.autodesk.dxf
- Hint: re-read file fresh, use longer/more unique old_string, or use write_file to replace entire file
- Warning: project.yml was last read with offset/limit pagination (partial view)

## Concepts
- project.yml patch failure
- Xcode project configuration
- QuickLook content types
- macOS app extension configuration

## Files
- `/Users/davec/Work/spotlights/DXF/project.yml`

_Importance: 5 · Confidence: 1_
