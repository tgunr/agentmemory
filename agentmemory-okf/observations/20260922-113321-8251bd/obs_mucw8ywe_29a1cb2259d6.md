---
type: CommandRun
title: Codesign inspection of MakerLookPreview app extension
description: Verified macOS code signature for /Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex
resource: agentmemory://observation/obs_mucw8ywe_29a1cb2259d6
tags: ["macOS code signing", "codesign inspection", "app extension", "universal binary", "Mach-O", "CDHash", "commandrun"]
timestamp: 2026-09-22T16:34:00.492394+00:00
source: agentmemory
session_id: 20260922_113321_8251bd
importance: 2
confidence: 1
---
# Summary

A codesign verification was run on the MakerLookPreview app extension embedded in MakerLook.app. The output shows a runtime-signed universal macOS app extension with a single chained Apple signature and a known CDHash. This establishes the extension’s code identity, signing chain, architecture, and runtime version.

## Facts
- Command: codesign -dvvv /Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex 2>&1 | head -50; exit_code 0.
- Executable path: /Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex/Contents/MacOS/MakerLookPreview.
- Bundle identifier: com.atomicgeese.makerlook.Preview.
- Format: bundle with Mach-O universal binary for x86_64 and arm64.
- CodeDirectory v=20500, size=4077, flags=0x10000(runtime), hashes=116+7, location=embedded; hash type sha256 size 32.
- CandidateCDHash and CDHash: 58450abd50b771d355763b3e12a39dc5d6d37c9c; CandidateCDHashFull: 58450abd50b771d355763b3e12a39dc5d6d37c9cfe27f5048be525e8c51d3cf3.
- CMSDigest equals the full CDHash and CMSDigestType=2.
- Signature size=4710; total signatures=1; chosen signature=1; internal requirements count=1 size=236; sealed resources version=2 rules=13 files=2.
- Signing authorities: Apple Mac OS Application Signing, Apple Worldwide Developer Relations Certification Authority, Apple Root CA.
- Info.plist entries=23; TeamIdentifier=2NF7226F45; Runtime Version=26.5.0.

## Concepts
- macOS code signing
- codesign inspection
- app extension
- universal binary
- Mach-O
- CDHash

## Files
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex`
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex/Contents/MacOS/MakerLookPreview`

_Importance: 2 · Confidence: 1_
