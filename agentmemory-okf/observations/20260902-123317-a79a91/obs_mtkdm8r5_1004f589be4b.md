---
type: Search
title: Tool search for vision, OCR, and video frame extraction
description: post_tool_call hook returned 110 available tools with category matches
resource: agentmemory://observation/obs_mtkdm8r5_1004f589be4b
tags: ["CLIP embeddings", "cross-modal image search", "text-to-video generation", "desktop automation", "LLM summarization", "search"]
timestamp: 2026-09-02T17:34:54.159157+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 3
confidence: 1
---
# Summary

A tool_search was executed to discover capabilities for image analysis, OCR, and video frame extraction. The search returned 110 available tools, with the most relevant being memory_vision_search for CLIP-based image search, video_generate for video synthesis, and computer_use for desktop automation. These tools provide multimodal and desktop interaction capabilities relevant to the requested domains.

## Facts
- Search queries: vision analyze image, ocr image text, video frame extraction
- 110 total tools available across sources
- mcp__agentmemory__memory_vision_search supports cross-modal image search via CLIP embeddings requiring AGENTMEMORY_IMAGE_EMBEDDINGS=true
- video_generate supports text-to-video, image-to-video, and reference-to-video generation
- computer_use drives desktop via cua-driver with background-first input delivery
- mcp__agentmemory__memory_crystallize compresses action chains into crystal digests via LLM summarization

## Concepts
- CLIP embeddings
- cross-modal image search
- text-to-video generation
- desktop automation
- LLM summarization

## Files
- `mcp__agentmemory__memory_vision_search`
- `video_generate`
- `computer_use`

_Importance: 3 · Confidence: 1_
