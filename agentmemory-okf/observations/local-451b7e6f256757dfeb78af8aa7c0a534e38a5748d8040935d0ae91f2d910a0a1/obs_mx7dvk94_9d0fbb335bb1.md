---
type: FileRead
title: Read extracted material export manifest.json
description: Verification artifact from a Hermes studio export, formatVersion 1, single material source with 2 snapshot entries
resource: agentmemory://observation/obs_mx7dvk94_9d0fbb335bb1
tags: ["material export manifest", "export snapshot format", "studio version compatibility", "localization/i18n name translations", "device code ZY015", "fileread"]
timestamp: 2026-12-03T09:59:58.024535+00:00
source: agentmemory
session_id: local-451b7e6f256757dfeb78af8aa7c0a534e38a5748d8040935d0ae91f2d910a0a1
importance: 3
confidence: 1
---
# Summary

Read the manifest.json produced by extracting a studio material export into /tmp/hermes-verify-mxs/extracted for verification. The manifest declares formatVersion 1 with studioVersion 1.11.9 and references a single material export source whose snapshot lists two ZY015 materials (Cut and Score variants). The read confirms structure and reveals localization discrepancies (basswood vs balsa/oak translations) and incomplete translations for the second material.

## Facts
- Path read: /tmp/hermes-verify-mxs/extracted/manifest.json (1 line, 1872 bytes, not truncated)
- Manifest fields: formatVersion=1, minStudioVersion="1.11.9", studioVersion="1.11.9", exportedAt=1796291484522
- exportSource[0]: type="material", dir="materials", entry="material.json"
- Snapshot contains 2 materials with paramCount=3 and effectCount=3 each, both deviceCodes=["ZY015"]
- Material 1: materialId local_4ee92ee9-60f1-4dce-9403-22abed9214f6, thumbnail materials/images/local_4ee92ee9-60f1-4dce-9403-22abed9214f6/cover.webp
- Material 1 name is fully localized in ~21 locales; English value "1/8\"(3mm) Basswood Plywood Mitinu Cut"; other locales use balsa/oak variants (e.g. ar "خشب البلسا الرقائقي", cs "Překližka z Balsa", zh-hant "楢木膠合板") indicating inconsistency between basswood and balsa/oak naming
- Material 2: materialId local_f6b65d84-42af-4544-99fd-ed77fc29d8ad, thumbnail materials/images/local_f6b65d84-42af-4544-99fd-ed77fc29d8ad/cover.webp, name localized only in en and zh as "1/8\"(3mm) Basswood Plywood Mitinu Score"

## Concepts
- material export manifest
- export snapshot format
- studio version compatibility
- localization/i18n name translations
- device code ZY015

## Files
- `/tmp/hermes-verify-mxs/extracted/manifest.json`

_Importance: 3 · Confidence: 1_
