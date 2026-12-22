---
type: CommandRun
title: DXF Quick Look app installation via terminal script
description: Deploy Quick Look plugin from Xcode DerivedData to /Applications
resource: agentmemory://observation/obs_mw6qd466_3f2092d1cee2
tags: ["macOS Quick Look plugin installation", "LaunchServices registration (lsregister)", "qlmanage cache reset", "Xcode DerivedData deployment", "commandrun"]
timestamp: 2026-11-07T18:22:03.862976+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 5
confidence: 1
---
# Summary

A shell script attempted to copy the DXF Quick Look app from Xcode DerivedData to /Applications, register it with LaunchServices, install its Quick Look extensions (DXFThumbnail and DXFPreview preview extensions), and restart the quicklookd service. The command exited with code 1, indicating it failed before completing, though the source app was located successfully. The operation involved a recursive delete of any existing installation at the destination and was auto-approved despite the safety flag.

## Facts
- Source app: /Users/davec/Library/Developer/Xcode/DerivedData/DXFQuickLook/Build/Products/Release/DXF Quick Look.app
- Destination: /Users/davec/Applications/DXF Quick Look.app
- Quick Look plugins installed: DXFThumbnail.appex and DXFPreview.appex
- LaunchServices registration performed with lsregister -f and -u
- Quick Look daemon restarted via qlmanage -r and killall quicklookd
- Command exit code: 1 (failed partway through execution)
- Command was flagged for recursive delete (rm -rf) and auto-approved by smart approval
- Only first ls -d output captured; remaining commands did not produce visible output

## Concepts
- macOS Quick Look plugin installation
- LaunchServices registration (lsregister)
- qlmanage cache reset
- Xcode DerivedData deployment

## Files
- `/Users/davec/Library/Developer/Xcode/DerivedData/DXFQuickLook/Build/Products/Release/DXF Quick Look.app`
- `/Users/davec/Applications/DXF Quick Look.app`

_Importance: 5 · Confidence: 1_
