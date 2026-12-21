---
type: Error
title: Quick Look extension entitlement check failed due to invalid terminal parameter
description: Attempted to inspect DXF Quick Look appex extensions but the terminal call used 'code' instead of 'command'.
resource: agentmemory://observation/obs_mua01f5h_a9ade77f2a50
tags: ["macOS Quick Look extensions", "code signing entitlements", "pluginkit", "terminal tool parameter error", "error"]
timestamp: 2026-09-20T15:56:48.243563+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 2
confidence: 1
---
# Summary

A diagnostic was attempted to determine whether the DXF Quick Look thumbnail and preview appex extensions have entitlements and are registered. The tool call used the wrong parameter name, so it failed before running any macOS inspection commands. This means the extension launch/entitlement question remains unresolved and needs a retry with terminal(command=...).

## Facts
- The terminal tool rejected the request because it received a 'code' parameter but requires a shell command in 'command'.
- The intended checks were codesign -d --entitlements :- for $HOME/Applications/DXF Quick Look.app/Contents/PlugIns/DXFThumbnail.appex and DXFPreview.appex.
- The intended pluginkit queries were for com.apple.quicklook.thumbnail and com.apple.quicklook.preview, filtered with grep -i dxf.
- No entitlement or pluginkit output was produced because the command never executed.

## Concepts
- macOS Quick Look extensions
- code signing entitlements
- pluginkit
- terminal tool parameter error

## Files
- `$HOME/Applications/DXF Quick Look.app/Contents/PlugIns/DXFThumbnail.appex`
- `$HOME/Applications/DXF Quick Look.app/Contents/PlugIns/DXFPreview.appex`

_Importance: 2 · Confidence: 1_
