---
type: CommandRun
title: OpenRouter vision call failed: gemini-2.5-flash model retired
description: Python inline script sent a downscaled photo to google/gemini-2.5-flash for visual analysis and got HTTP 404
resource: agentmemory://observation/obs_mx9gid5e_b1c8588c668e
tags: ["OpenRouter API", "vision model invocation", "model deprecation / 404", "PIL image preprocessing", "base64 data URL", "exif_transpose", "image analysis prompt", "commandrun"]
timestamp: 2026-12-04T20:49:13.490750+00:00
source: agentmemory
session_id: 20261204_144635_356f49
importance: 4
confidence: 1
---
# Summary

The agent attempted an OpenRouter vision request to analyze a photographed board image using google/gemini-2.5-flash, but the call failed with HTTP 404 because that model is no longer served by any provider on OpenRouter. The image preprocessing worked correctly, so the fix is simply to switch to a currently available multimodal model and re-run. The described analysis (colored epoxy-like shapes, outlines, wood tone) has not yet been performed.

## Facts
- Command loaded OPENROUTER_API_KEY from /Users/davec/.hermes/.env (quote-stripped) and asserted it was present.
- Image prepared with PIL: exif_transpose, convert to RGB, thumbnail to max 1800x1800, saved as JPEG quality 87, base64 data URL.
- Input image: /Users/davec/.hermes/cache/documents/native-inputs/acba11a909d09b6490346f99fb2ee3c5a1e1442ff7f93bdc13dcdae20fd808b5/dashboard_20261204_143844_8d119a7f_IMG_0791.jpg
- Prompt asked the model to study a photographed board and describe epoxy-like colored shapes vs. wood, dark outlines, whether colored areas are bounded or shared backdrop cells, approximate count, wood lightness, and color variation — explicitly separating direct observation from uncertainty and not inferring CAD source.
- Request: POST https://openrouter.ai/api/v1/chat/completions, model google/gemini-2.5-flash, max_tokens 650, timeout 100s, script timeout 130s, workdir /Volumes/www.
- Response: HTTP 404, error message "google/gemini-2.5-flash is no longer available on OpenRouter: no provider serves this model anymore. See available models at https://openrouter.ai/models".
- No image analysis was obtained; process exit_code 0 because the script printed the error rather than raising.

## Concepts
- OpenRouter API
- vision model invocation
- model deprecation / 404
- PIL image preprocessing
- base64 data URL
- exif_transpose
- image analysis prompt

## Files
- `/Users/davec/.hermes/.env`
- `/Users/davec/.hermes/cache/documents/native-inputs/acba11a909d09b6490346f99fb2ee3c5a1e1442ff7f93bdc13dcdae20fd808b5/dashboard_20261204_143844_8d119a7f_IMG_0791.jpg`

_Importance: 4 · Confidence: 1_
