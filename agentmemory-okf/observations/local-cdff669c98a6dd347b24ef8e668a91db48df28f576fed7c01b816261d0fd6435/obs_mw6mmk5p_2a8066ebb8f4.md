---
type: CommandRun
title: Quick Look plugin toggle and DXF preview test
description: pluginkit disabled DXFQuickLook2 and enabled MakerLook; qlmanage preview of 1.dxf produced no output
resource: agentmemory://observation/obs_mw6mmk5p_2a8066ebb8f4
tags: ["Quick Look", "pluginkit", "qlmanage", "DXF preview", "macOS Quick Look plugins", "commandrun"]
timestamp: 2026-11-07T16:37:26.025017+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 4
confidence: 1
---
# Summary

Toggled the active Quick Look generator from DXF Quick Look to MakerLook's preview plugin, then tested rendering a DXF file. The qlmanage preview test failed to produce any preview output, returning exit code 1.

## Facts
- Ran pluginkit -e ignore -i com.davec.DXFQuickLook2.Preview to disable the user DXF extension
- Ran pluginkit -e use -i com.atomicgeese.makerlook.Preview to enable MakerLook preview
- pluginkit status shows com.atomicgeese.makerlook.Preview (+) enabled and com.davec.DXFQuickLook2.Preview (-) disabled
- qlmanage -p -o /tmp/qlout3 "/Users/davec/Desktop/1.dxf" reported: did not produce any preview
- Command exit code was 1

## Concepts
- Quick Look
- pluginkit
- qlmanage
- DXF preview
- macOS Quick Look plugins

## Files
- `/Users/davec/Desktop/1.dxf`
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex`
- `/Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFPreview.appex`

_Importance: 4 · Confidence: 1_
