---
type: CommandRun
title: Code signing entitlement and Gatekeeper check for DXF Quick Look app
description: Inspected main bundle and DXFPreview.appex entitlements, then spctl assessment
resource: agentmemory://observation/obs_mw6mlzsf_b68378e9842c
tags: ["macOS code signing entitlements", "Gatekeeper spctl notarization", "Quick Look appex extension", "com.apple.security.get-task-allow", "com.apple.security.app-sandbox", "commandrun"]
timestamp: 2026-11-07T16:36:59.629247+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 5
confidence: 1
---
# Summary

Ran codesign and spctl to diagnose why the DXF Quick Look app may not run. Both the main bundle and its Preview appex are signed by Developer ID David Carlton (BG856GB4D8) with get-task-allow enabled, and the appex also has app-sandbox. Gatekeeper rejects the app because it is an unnotarized Developer ID build.

## Facts
- Main app: /Users/davec/Applications/DXF Quick Look.app, identifier com.davec.DXFQuickLook2, Mach-O universal (x86_64 arm64), signed Sep 27 2026, TeamIdentifier BG856GB4D8
- Main app entitlement: com.apple.security.get-task-allow = true
- Appex: Contents/PlugIns/DXFPreview.appex, identifier com.davec.DXFQuickLook2.Preview, entitlements com.apple.security.app-sandbox = true and com.apple.security.get-task-allow = true
- spctl result: rejected, source=Unnotarized Developer ID, origin=Developer ID Application: David Carlton (BG856GB4D8), exit code 3

## Concepts
- macOS code signing entitlements
- Gatekeeper spctl notarization
- Quick Look appex extension
- com.apple.security.get-task-allow
- com.apple.security.app-sandbox

## Files
- `/Users/davec/Applications/DXF Quick Look.app`
- `/Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFPreview.appex`

_Importance: 5 · Confidence: 1_
