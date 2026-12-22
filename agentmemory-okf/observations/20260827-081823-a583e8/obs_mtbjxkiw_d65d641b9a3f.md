---
type: Search
title: Tool capability search across Python files
description: Searched tools/*.py for browser, TTS, image generation, Feishu, Yuanbao, and Home Assistant integrations
resource: agentmemory://observation/obs_mtbjxkiw_d65d641b9a3f
tags: ["browser automation", "Playwright", "chromium", "text-to-speech", "edge-tts", "image generation", "Feishu", "Yuanbao", "search"]
timestamp: 2026-08-27T13:21:44.740919+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 5
confidence: 1
---
# Summary

A search across Python files in the tools directory identified integrations for browser automation (Playwright/chromium), text-to-speech (edge-tts), image generation, Feishu drive/doc and messaging, Yuanbao messaging, and Home Assistant authentication via HASS_TOKEN. The results show concrete function definitions, schema constants, dependency declarations, and platform-specific regex handling. This matters because it maps which tools implement each capability and where the integration points live.

## Facts
- Search matched 40 results across 10 Python files in the tools directory
- tools/browser_tool.py contains chromium detection functions and Playwright sandbox bypass logic
- tools/tts_tool.py references edge-tts installation and availability checking
- tools/image_generation_tool.py defines image_generate_tool function and IMAGE_GENERATE_SCHEMA
- tools/homeassistant_tool.py authenticates via HASS_TOKEN environment variable or secret
- tools/send_message_tool.py handles FEISHU and YUANBAO platform target references with regex patterns
- tools/feishu_drive_tool.py defines schemas for list comments, list replies, reply, and add comment
- tools/feishu_doc_tool.py defines FEISHU_DOC_READ_SCHEMA
- tools/lazy_deps.py lists edge-tts==7.2.7 as a lazy dependency for tts.edge
- tools/registry.py references browser checks probing Playwright and Modal/Docker requirements

## Concepts
- browser automation
- Playwright
- chromium
- text-to-speech
- edge-tts
- image generation
- Feishu
- Yuanbao
- Home Assistant
- HASS_TOKEN

## Files
- `tools/browser_tool.py`
- `tools/tts_tool.py`
- `tools/image_generation_tool.py`
- `tools/homeassistant_tool.py`
- `tools/send_message_tool.py`
- `tools/feishu_drive_tool.py`
- `tools/feishu_doc_tool.py`
- `tools/lazy_deps.py`
- `tools/registry.py`
- `tools/voice_client_config.py`

_Importance: 5 · Confidence: 1_
