---
type: discovery
title: No DXF QuickLook plugin registered; Inkscape owns DXF UTI
description: Diagnostic: pluginkit + lsregister output for DXF QuickLook/UTI handling
resource: agentmemory://observation/obs_mu9zmw60_4d1abec905f1
tags: ["QuickLook plugin", "pluginkit", "LaunchServices lsregister", "UTI uniform type identifier", "DXF", "macOS file preview extension", "Inkscape", "discovery"]
timestamp: 2026-09-20T15:45:30.454171+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 6
confidence: 1
---
# Summary

Diagnostic run on macOS to check whether a DXF QuickLook plugin was installed and which app owns DXF uniform type identifiers. pluginkit found neither thumbnail nor preview extensions targeting DXF, while LaunchServices registration shows Inkscape is the current owner/handler for com.autodesk.dxf and com.autodesk.mac.dxf. This indicates a DXF QuickLook extension still needs to be installed/registered, or the existing one is failing to load into pluginkit.

## Facts
- pluginkit -m -v -p com.apple.quicklook.thumbnail returned no matches for dxf/DXFQuickLook, so no DXF thumbnail extension is installed.
- pluginkit -m -v -p com.apple.quicklook.preview also returned no matches for dxf/DXFQuickLook, so no DXF preview extension is installed.
- lsregister -dump shows Inkscape as the registered handler claiming the DXF UTIs com.autodesk.dxf and com.autodesk.mac.dxf.
- Inkscape also claims the 'DXF ' dynamic UTI (dyn.ah62d4rv4gk8yk0cgea) plus many other vector formats (AI, SVG/SVGZ, EMF/WMF, CDR/CDT, WPG, HPGL/PLT, XAML, Visio).
- The queried binary path is /System/Library/Frameworks/CoreServices.framework/Frameworks/LaunchServices.framework/Support/lsregister.

## Concepts
- QuickLook plugin
- pluginkit
- LaunchServices lsregister
- UTI uniform type identifier
- DXF
- macOS file preview extension
- Inkscape

## Files
- `/System/Library/Frameworks/CoreServices.framework/Frameworks/LaunchServices.framework/Support/lsregister`

_Importance: 6 · Confidence: 1_
