---
type: discovery
title: image_generate tool schema discovered
description: tool_describe returned parameters for image generation and editing
resource: agentmemory://observation/obs_mxm0vnqq_7814f10a0de6
tags: ["image generation", "tool schema discovery", "image-to-image editing", "text-to-image", "discovery"]
timestamp: 2026-12-13T15:52:40.178059+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 3
confidence: 1
---
# Summary

The system queried the image_generate tool definition via tool_describe, confirming it supports both text-to-image generation and image-to-image editing with optional upscaling and up to 9 reference images. Results are delivered through the `image` field as a URL or absolute file path. This establishes the available interface for image generation without executing any generation itself.

## Facts
- tool_describe called with names=["image_generate"], status ok, duration 326ms
- image_generate supports text-to-image and image-to-image editing via image_url parameter
- Parameters: prompt (required), aspect_ratio (landscape/square/portrait, default landscape), image_url, reference_image_urls (max 9), upscale (boolean)
- Results returned in the `image` field as a URL or absolute file path
- task_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4

## Concepts
- image generation
- tool schema discovery
- image-to-image editing
- text-to-image

_Importance: 3 · Confidence: 1_
