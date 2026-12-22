---
type: Search
title: Search for ports :8080 and :8083 in /Users/davec
description: post_tool_call hook for search_files with pattern :8080|:8083
resource: agentmemory://observation/obs_mt9245lv_e2e9ddd19405
tags: ["file content search", "localhost:8080 port references", "search"]
timestamp: 2026-08-25T19:27:26.558224+00:00
source: agentmemory
session_id: 20260825_141931_bb0a47
importance: 3
confidence: 1
---
# Summary

A content search was run across /Users/davec for occurrences of ports 8080 or 8083, returning 48 matches spread across cache files, source code, documentation, and downloaded assets. The results confirm port 8080 is referenced in several contexts including a Factor HTTP server example, an Amazon frontend mock endpoint, and various HTTP proxy configuration snippets.

## Facts
- Searched /Users/davec directory tree for content matching regex :8080|:8083
- Total match count: 48 across multiple files
- Matches found in OpenWebUI embedding cache, emacs-wiki.el, Factor tour.factor, Amazon product JS files, pm-unsplit.info, pm.info-16, and ComfyUI qwen25_tokenizer vocab.json
- Matches reference localhost:8080 in Factor server startup, Amazon mock endpoint http://localhost:8080, and various proxy URLs
- No matches for :8083 were shown in the truncated output

## Concepts
- file content search
- localhost:8080 port references

## Files
- `/Users/davec/openwebui_env/lib/python3.12/site-packages/open_webui/data/cache/embedding/models/models--sentence-transformers--all-MiniLM-L6-v2/blobs/cb202bfe2e3c98645018a6d12f182a434c9d3e02`
- `/Users/davec/emacs/(contributed)/emacs-wiki.el`
- `/Users/davec/Factor-arm64-port/basis/help/tour/tour.factor`
- `/Users/davec/usr/info/pm-unsplit.info`
- `/Users/davec/usr/info/pm.info-16`
- `/Users/davec/ComfyUI-Installs/ComfyUI/ComfyUI/comfy/text_encoders/qwen25_tokenizer/vocab.json`

_Importance: 3 · Confidence: 1_
