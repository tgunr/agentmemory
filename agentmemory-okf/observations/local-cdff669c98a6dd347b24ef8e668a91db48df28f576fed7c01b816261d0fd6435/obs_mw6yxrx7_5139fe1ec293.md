---
type: CommandRun
title: Build and reinstall DXF Quick Look app succeeded
description: Release build of DXFQuickLook scheme, deployed to ~/Applications
resource: agentmemory://observation/obs_mw6yxrx7_5139fe1ec293
tags: ["Xcode build", "Quick Look plugin registration", "macOS app deployment", "commandrun"]
timestamp: 2026-11-07T22:22:04.695898+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 5
confidence: 1
---
# Summary

The Release configuration build of the DXFQuickLook scheme succeeded. The built app was copied to ~/Applications, old conflicting plug-ins were disabled, Quick Look services were reset, and the app was reinstalled successfully.

## Facts
- Build completed with "** BUILD SUCCEEDED **"
- Removed previous install at ~/Applications/DXF Quick Look.app
- Copied new build from DerivedData Release products to ~/Applications
- Registered app and plug-ins via lsregister and pluginkit
- Enabled com.davec.DXFQuickLook2.Thumbnail, disabled competing com.atomicgeese.makerlook plugins
- Reset Quick Look cache and killed pkd/quicklookd/ThumbnailsAgent processes
- Exit code 0, output "reinstalled"

## Concepts
- Xcode build
- Quick Look plugin registration
- macOS app deployment

## Files
- `/Users/davec/Desktop/DXF/QuickLook/DXFQuickLook.xcodeproj`

_Importance: 5 · Confidence: 1_
