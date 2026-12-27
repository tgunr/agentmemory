---
type: Search
title: Tool search for image OCR and vision analysis
description: Tool discovery query for OCR and screenshot image analysis
resource: agentmemory://observation/obs_mtm1uqv7_417448bf9bab
tags: ["image OCR", "vision search", "CLIP embeddings", "computer use automation", "MCP tool discovery", "screenshot analysis", "search"]
timestamp: 2026-09-03T21:41:07.840738+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 2
confidence: 1
---
# Summary

The agent searched available tools for image OCR and screenshot analysis. Results surfaced a CLIP-based vision memory search, desktop automation, video generation, and preview tools, but no dedicated OCR extractor in the returned matches. This matters for selecting the right capability before processing an image or screenshot.

## Facts
- tool_search queried "analyze image vision OCR screenshot" and "OCR text from image file" with total_available=73; the first query matched mcp__agentmemory__memory_vision_search, video_generate, computer_use, x_search, and mcp__sequential_thinking__sequentialthinking; the second matched video_generate, desktop_preview, mcp__agentmemory__memory_vision_search, mcp__agentmemory__memory_claude_bridge_sync, and mcp__agentmemory__memory_file_history.
- mcp__agentmemory__memory_vision_search is cross-modal image search via CLIP embeddings; queryText finds screenshots matching a description, while queryImageBase64 or queryImageRef finds similar images; it requires AGENTMEMORY_IMAGE_EMBEDDINGS=true.
- computer_use drives the desktop via cua-driver for screenshots, mouse, keyboard, scroll, and drag on macOS, Windows, and Linux; input is background-first and can target hidden or minimized windows without stealing cursor or focus; escalation can use pixel coordinates or delivery_mode=foreground.
- video_generate creates text-to-video, image-to-video, or reference-guided video output; prompt is required; video edit and extend workflows are not included in this unified surface.
- desktop_preview can open, close, or read the chat preview pane; read returns kind, url, title, text, start, end, and total_chars for the currently shown content.
- No dedicated OCR text-extraction tool appeared in the returned matches; vision search, desktop preview, or computer use may be relevant depending on whether the image is searchable, displayed, or accessible on screen.

## Concepts
- image OCR
- vision search
- CLIP embeddings
- computer use automation
- MCP tool discovery
- screenshot analysis

_Importance: 2 · Confidence: 1_
