---
type: CommandRun
title: Quick Look preview test for MakerLook DXF extension
description: qlmanage test of MakerLookPreview.appex with UTI com.atomicgeese.dxf
resource: agentmemory://observation/obs_mucwb6i2_2c2e8a9d7f59
tags: ["Quick Look preview extension", "qlmanage", "Uniform Type Identifier (UTI)", "com.atomicgeese.dxf", "MakerLookPreview.appex", "commandrun"]
timestamp: 2026-09-22T16:35:43.653989+00:00
source: agentmemory
session_id: 20260922_113321_8251bd
importance: 5
confidence: 1
---
# Summary

Ran qlmanage to test whether the MakerLookPreview Quick Look extension produces a preview for DXF files using UTI com.atomicgeese.dxf. The extension did not produce any preview, indicating the Quick Look plugin may not be properly registered or functional for this content type.

## Facts
- Command: qlmanage -p /Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex -c com.atomicgeese.dxf -o /tmp
- Result: MakerLookPreview.appex did not produce any preview for com.atomicgeese.dxf
- Exit code: 0, no error reported
- Output captured via head -80, testing Quick Look preview generation

## Concepts
- Quick Look preview extension
- qlmanage
- Uniform Type Identifier (UTI)
- com.atomicgeese.dxf
- MakerLookPreview.appex

## Files
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex`

_Importance: 5 · Confidence: 1_
