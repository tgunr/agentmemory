---
type: CommandRun
title: List files in MakerLookPreview app extension bundle
description: Terminal find command on MakerLookPreview.appex Contents directory
resource: agentmemory://observation/obs_mucwaxrk_87cd1b70816f
tags: ["macOS app extension bundle", "MakerLookPreview.appex", "file system reconnaissance", "commandrun"]
timestamp: 2026-09-22T16:35:32.334154+00:00
source: agentmemory
session_id: 20260922_113321_8251bd
importance: 2
confidence: 1
---
# Summary

A terminal find command enumerated files up to depth 2 inside MakerLookPreview.appex/Contents, returning three files: CodeResources, the MakerLookPreview executable, and Info.plist. This reveals the standard macOS app extension bundle structure for the MakerLook Preview extension.

## Facts
- Found _CodeSignature/CodeResources under Contents
- Found executable MakerLookPreview under Contents/MacOS
- Found Info.plist under Contents/Info.plist
- Command exited with code 0 and no error

## Concepts
- macOS app extension bundle
- MakerLookPreview.appex
- file system reconnaissance

## Files
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex/Contents/_CodeSignature/CodeResources`
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex/Contents/MacOS/MakerLookPreview`
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex/Contents/Info.plist`

_Importance: 2 · Confidence: 1_
