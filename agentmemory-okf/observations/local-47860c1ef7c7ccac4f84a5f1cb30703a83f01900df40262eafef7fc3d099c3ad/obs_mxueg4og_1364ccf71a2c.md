---
type: Search
title: Attempted to fetch PopClip guide pages for permissions/install/extensions
description: URLs returned an HTML shell with a VuePress hash map rather than markdown content
resource: agentmemory://observation/obs_mxueg4og_1364ccf71a2c
tags: ["VuePress", "PopClip", "documentation fetch", "search"]
timestamp: 2026-12-19T12:34:39.664183+00:00
source: agentmemory
session_id: local-47860c1ef7c7ccac4f84a5f1cb30703a83f01900df40262eafef7fc3d099c3ad
importance: 2
confidence: 1
---
# Summary

The curl requests to PopClip's guide markdown URLs did not return usable markdown; instead they returned a VuePress HTML shell with a filename-to-hash map. No accessibility or permission documentation content was actually extracted from these three pages.

## Facts
- Command looped over https://www.popclip.app/guide/permissions.md, guide/install.md, and guide/extensions.md
- Responses were HTML pages containing window.__VP_HASH_MAP__ mapping markdown filenames to hashes, not rendered markdown
- Grep for "accessibility|permission|privacy" only matched the hash-map keys; no substantive permission/privacy text retrieved
- Output was truncated by the terminal tool

## Concepts
- VuePress
- PopClip
- documentation fetch

_Importance: 2 · Confidence: 1_
