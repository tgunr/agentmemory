---
type: CommandRun
title: Inspect code signing of MakerLookThumbnail app extension
description: codesign -dvvv output for MakerLookThumbnail.appex
resource: agentmemory://observation/obs_mucw8zqm_2ea2c79d1891
tags: ["macOS code signing", "codesign", "app extension", "Mach-O universal binary", "TeamIdentifier", "commandrun"]
timestamp: 2026-09-22T16:34:01.579683+00:00
source: agentmemory
session_id: 20260922_113321_8251bd
importance: 4
confidence: 1
---
# Summary

Ran codesign -dvvv to inspect the code signature of the MakerLookThumbnail app extension. The binary is signed by Apple with a valid chain from Apple Root CA, is a universal Mach-O bundle for x86_64 and arm64, and belongs to team 2NF7226F45.

## Facts
- Executable: /Applications/MakerLook.app/Contents/PlugIns/MakerLookThumbnail.appex/Contents/MacOS/MakerLookThumbnail
- Identifier: com.atomicgeese.makerlook.Thumbnail
- Format: bundle with Mach-O universal (x86_64 arm64)
- TeamIdentifier: 2NF7226F45
- Signing authority chain: Apple Mac OS Application Signing → Apple Worldwide Developer Relations Certification Authority → Apple Root CA
- SHA-256 CDHash: 5696ad4c16c105fdc4bcb3214c657850f122312774dc461931149f0d532b12b3
- Runtime Version: 26.5.0
- Exit code: 0

## Concepts
- macOS code signing
- codesign
- app extension
- Mach-O universal binary
- TeamIdentifier

## Files
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookThumbnail.appex`

_Importance: 4 · Confidence: 1_
