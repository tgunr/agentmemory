---
type: WebFetch
title: PopClip config format documentation fetched
description: Reading https://www.popclip.app/dev/config
resource: agentmemory://observation/obs_mxubaynm_6ba4d62a6a9b
tags: ["PopClip extension config", "YAML 1.2", "localized strings", "webfetch"]
timestamp: 2026-12-19T11:06:39.730595+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 4
confidence: 1
---
# Summary

Fetched the PopClip config format documentation. The page confirms three supported config formats with YAML recommended, describes file naming conventions, YAML 1.2 parsing, and localized string handling. Output was truncated before covering action properties and top-level properties pages.

## Facts
- PopClip extensions are defined by a configuration dictionary provided via snippet or package
- Supported config formats: YAML (recommended), JSON, plist
- YAML config file must be named Config.yaml; JSON config file must be named Config.json
- PopClip's YAML parser expects YAML 1.2
- Localized string fields may be a plain string or a dictionary mapping language codes to strings
- Localized dictionaries require an en fallback string
- Example extension config shown for Yoink (at.EternalStorms.Yoink.PopClipExtension)

## Concepts
- PopClip extension config
- YAML 1.2
- localized strings

_Importance: 4 · Confidence: 1_
