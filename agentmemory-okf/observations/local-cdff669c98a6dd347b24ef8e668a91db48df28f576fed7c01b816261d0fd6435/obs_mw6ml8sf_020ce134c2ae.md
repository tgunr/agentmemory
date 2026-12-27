---
type: CommandRun
title: macOS LaunchServices DXF handler lookup
description: Querying secure LaunchServices handlers for Atomic Geese and Autodesk DXF associations
resource: agentmemory://observation/obs_mw6ml8sf_020ce134c2ae
tags: ["LaunchServices handlers", "macOS file associations", "DXF file handler", "com.atomicgeese.makerlook", "commandrun"]
timestamp: 2026-11-07T16:36:24.635446+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 3
confidence: 1
---
# Summary

Queried macOS LaunchServices secure preference domain to inspect URL scheme and content type handlers matching Atomic Geese and Autodesk DXF. Found that com.atomicgeese.makerlook is registered as the handler for both com.atomicgeese.dxf and com.autodesk.mac.dxf content types, alongside other app handlers like VS Code, DeepAgent, BetterTouchTool, and Xcode.

## Facts
- Ran: defaults read com.apple.LaunchServices/com.apple.launchservices.secure 2>/dev/null | grep -iB6 -A8 'atomicgeese\|autodesk.mac.dxf' | head -80
- Handler com.atomicgeese.makerlook registered for content type com.atomicgeese.dxf (modification date 812148525)
- Handler com.atomicgeese.makerlook registered for content type com.autodesk.mac.dxf (modification date 811759161)
- Other handlers observed: com.microsoft.vscode, com.deepagent.desktoplistener (URL scheme deepagent-listener), com.hegenberg.bettertouchtool-setapp (URL scheme btt), com.apple.dt.xcode (URL scheme x-source-tag)

## Concepts
- LaunchServices handlers
- macOS file associations
- DXF file handler
- com.atomicgeese.makerlook

_Importance: 3 · Confidence: 1_
