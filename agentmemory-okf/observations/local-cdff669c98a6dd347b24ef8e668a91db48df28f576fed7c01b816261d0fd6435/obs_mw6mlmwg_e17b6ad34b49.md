---
type: CommandRun
title: DXF file type and Quick Look plugin inspection
description: Checked UTI and registered Quick Look generators for /Users/davec/Desktop/1.dxf
resource: agentmemory://observation/obs_mw6mlmwg_e17b6ad34b49
tags: ["Quick Look plugin", "Uniform Type Identifier (UTI)", "qlmanage", "pluginkit", "commandrun"]
timestamp: 2026-11-07T16:36:42.922840+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 4
confidence: 1
---
# Summary

Ran mdls and pluginkit/qlmanage to diagnose DXF file Quick Look behavior. The file is typed as com.atomicgeese.dxf. Two Quick Look generators are registered: DXF Quick Look 2 (enabled) and MakerLook (disabled). qlmanage's plugin index shows no dxf entries.

## Facts
- File /Users/davec/Desktop/1.dxf has UTI com.atomicgeese.dxf
- Content type tree: com.atomicgeese.dxf, public.data, public.item, public.text, public.content
- Enabled Quick Look plugin: com.davec.DXFQuickLook2 (Thumbnail 1.0, Preview 1.0) from /Users/davec/Applications/DXF Quick Look.app
- Disabled Quick Look plugins: com.atomicgeese.makerlook (Thumbnail 1.1.4, Preview 1.1.4) from /Applications/MakerLook.app
- qlmanage plugin list contains 0 entries matching dxf

## Concepts
- Quick Look plugin
- Uniform Type Identifier (UTI)
- qlmanage
- pluginkit

## Files
- `/Users/davec/Desktop/1.dxf`
- `/Users/davec/Applications/DXF Quick Look.app`
- `/Applications/MakerLook.app`

_Importance: 4 · Confidence: 1_
