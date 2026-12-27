---
type: file_edit
title: Patch quicklook-extensions skill documentation
description: skill_manage patch on quicklook-extensions
resource: agentmemory://observation/obs_mw6z7x0g_eaf2cec8bd6d
tags: ["Quick Look extensions", "DXF file rendering", "QLThumbnailReply", "pluginkit", "xcodegen", "QLIsDataBasedPreview", "file_edit"]
timestamp: 2026-11-07T22:29:57.853909+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 5
confidence: 1
---
# Summary

A patch was applied to the quicklook-extensions skill, replacing a single XcodeGen build note with expanded documentation covering real geometry rendering for CAD files in Quick Look extensions and handling cases where a vendor extension steals the .dxf UTI. The change significantly enriches the skill with practical debugging and rendering details for QL thumbnail providers.

## Facts
- Action: patch on skill "quicklook-extensions"; 1 operation applied, success=true
- Old string covered only XcodeGen/xcodebuild build guidance for specs in parent directories
- New string expands with CAD/DXF rendering guidance: QLThumbnailReply backing-store sizing, fill order (bounding box first, separations last), DXF splines (degree 3, flags 70=11, rational de Boor, 16 samples per control point), QLIsDataBasedPreview spinner-free previews
- New string adds vendor UTI conflict section: .dxf resolving to competitor UTI (e.g. com.atomicgeese.dxf), detection via log show on com.apple.quicklook.ThumbnailsAgent, pluginkit -r/-a to unregister/re-register competitor extensions
- file_path in result was null

## Concepts
- Quick Look extensions
- DXF file rendering
- QLThumbnailReply
- pluginkit
- xcodegen
- QLIsDataBasedPreview

_Importance: 5 · Confidence: 1_
