---
type: FileRead
title: Read vision_tools.py image analysis implementation
description: Read /Users/davec/.hermes/hermes-agent/tools/vision_tools.py at offset 893 with limit 130; output was truncated
resource: agentmemory://observation/obs_mx99rqyl_eef48bf6b0fa
tags: ["vision LLM integration", "image preprocessing", "base64 data URL", "automatic image resizing", "retry logic", "auxiliary client provider fallback", "Python async", "fileread"]
timestamp: 2026-12-04T17:40:33.981076+00:00
source: agentmemory
session_id: 20261204_113509_4beb45
importance: 4
confidence: 1
---
# Summary

The read shows the vision analysis tool image staging and LLM call logic in vision_tools.py. It encodes images to base64, retries with a resized copy on size failures, and handles empty model output once. check_video_requirements documents the auxiliary vision provider fallback and probe-mode behavior.

## Facts
- vision_analyze_tool is an async function accepting image_url, user_prompt, optional model, task_id, and region, and returns an image description string; temporary images live under $HERMES_HOME/cache/vision/.
- Its stage function prepares the image with _prepare_image using validate_decode=False, encodes it to a base64 data URL on the CPU executor, and sends it at full resolution first while logging image sizes.
- If the base64 payload exceeds _MAX_BASE64_BYTES or an API image-size error occurs while the payload exceeds _RESIZE_TARGET_BYTES, it auto-resizes and retries; if still too large it raises ValueError using _too_large_message.
- Empty vision LLM content triggers one retry through _call_vision_llm, and the result is combined with a scale note from _build_scale_note using _scale_info and prepared.crop_offset.
- check_video_requirements returns True when call_llm(task=vision) can resolve a client; it mirrors explicit auxiliary.vision.provider then auto fallback to main provider, openrouter, and nous, skips real SDK construction in probe mode, and avoids a blanket except so resolver crashes reach the registry with a traceback; it references issue #31179.

## Concepts
- vision LLM integration
- image preprocessing
- base64 data URL
- automatic image resizing
- retry logic
- auxiliary client provider fallback
- Python async

## Files
- `/Users/davec/.hermes/hermes-agent/tools/vision_tools.py`

_Importance: 4 · Confidence: 1_
