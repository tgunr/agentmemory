---
type: CommandRun
title: Verify Gatekeeper status for MakerLook app and plugins
description: Running spctl to check code signing and security assessment
resource: agentmemory://observation/obs_muh4e5jm_c9d46892f9de
tags: ["Gatekeeper", "spctl", "macOS code signing", "app extension bundle structure", "commandrun"]
timestamp: 2026-09-25T15:33:04.015445+00:00
source: agentmemory
session_id: 20260925_095139_830bf9
importance: 6
confidence: 1
---
# Summary

The user checked the security assessment of the MakerLook application and its associated app extensions using spctl. While the main application is accepted via TestFlight, the two app extensions are being rejected by Gatekeeper, likely due to incorrect bundle structures or missing metadata.

## Facts
- /Applications/MakerLook.app is accepted (source=Testflight)
- /Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex is rejected
- /Applications/MakerLook.app/Contents/PlugIns/MakerLookThumbnail.appex is rejected
- Rejection reason for app extensions: "the code is valid but does not seem to be an app"

## Concepts
- Gatekeeper
- spctl
- macOS code signing
- app extension bundle structure

## Files
- `/Applications/MakerLook.app`
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex`
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookThumbnail.appex`

_Importance: 6 · Confidence: 1_
