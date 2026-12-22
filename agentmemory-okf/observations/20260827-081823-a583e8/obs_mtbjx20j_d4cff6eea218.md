---
type: Search
title: Toolsets.py configuration search results
description: Searched toolsets.py for browser, tts, image_gen, homeassistant, feishu, yuanbao patterns
resource: agentmemory://observation/obs_mtbjx20j_d4cff6eea218
tags: ["toolset configuration", "browser automation tools", "platform integration groups", "hermes platform variants", "search"]
timestamp: 2026-08-27T13:21:20.752744+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 5
confidence: 1
---
# Summary

Searched toolsets.py to map out tool group definitions for browser automation, TTS, image generation, Home Assistant, Feishu, and Yuanbao integrations. The file contains centralized toolset configuration with named groups that can be included in coding-focused and platform-specific toolsets. Hermes variants extend platform tools to messaging integrations.

## Facts
- Found 56 total matches in ./toolsets.py
- Vision/image tools defined at lines 46, 142, 448 include vision_analyze and image_generate
- Browser tool group at line 182 includes browser_navigate, browser_snapshot, browser_click, browser_type, browser_scroll, browser_back, browser_press, browser_get_images, browser_vision, browser_console, browser_cdp, browser_dialog, browser_exec, web_search
- TTS tool group defined at line 207
- Homeassistant tool group defined at line 285
- Yuanbao tool group defined at line 325, Feishu doc at line 337, Feishu drive at line 343
- Hermes platform variants exist: hermes-homeassistant (line 528), hermes-feishu (line 558), hermes-yuanbao (line 594)
- Hermes-yuanbao references module tools.yuanbao_tools at line 603

## Concepts
- toolset configuration
- browser automation tools
- platform integration groups
- hermes platform variants

## Files
- `./toolsets.py`

_Importance: 5 · Confidence: 1_
