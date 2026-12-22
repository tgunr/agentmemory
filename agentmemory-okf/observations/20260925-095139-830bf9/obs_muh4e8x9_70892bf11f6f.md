---
type: CommandRun
title: Explored MakerLook.app bundle directory structure
description: Listed app bundle contents and plug-ins via terminal find commands
resource: agentmemory://observation/obs_muh4e8x9_70892bf11f6f
tags: ["macOS app bundle", "App Extension (.appex)", "commandrun"]
timestamp: 2026-09-25T15:33:08.394267+00:00
source: agentmemory
session_id: 20260925_095139_830bf9
importance: 3
confidence: 1
---
# Summary

A terminal find command traversed /Applications/MakerLook.app to depth 3 for directories and depth 2 for plug-in files. The output revealed a standard macOS app bundle containing two App Extension targets (.appex) for preview and thumbnail functionality, plus a core bundle resource. This matters because it indicates MakerLook is a macOS app with system extensions likely used for file preview/thumbnail generation.

## Facts
- MakerLook.app is located at /Applications/MakerLook.app
- The bundle contains two app extensions: MakerLookPreview.appex and MakerLookThumbnail.appex under Contents/PlugIns
- A core bundle named MakerLookCore_MakerLookCore.bundle exists under Contents/Resources
- Standard macOS bundle directories present: _CodeSignature, _MASReceipt, MacOS, Resources

## Concepts
- macOS app bundle
- App Extension (.appex)

## Files
- `/Applications/MakerLook.app`

_Importance: 3 · Confidence: 1_
