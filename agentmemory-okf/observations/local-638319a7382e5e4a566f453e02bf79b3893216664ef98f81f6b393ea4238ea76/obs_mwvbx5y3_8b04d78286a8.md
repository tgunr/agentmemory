---
type: discovery
title: Discover image_generate tool specification
description: Tool description lookup for image generation capabilities
resource: agentmemory://observation/obs_mwvbx5y3_8b04d78286a8
tags: ["text-to-image", "image-to-image", "aspect ratio", "upscaling", "discovery"]
timestamp: 2026-11-24T23:31:59.451891+00:00
source: agentmemory
session_id: local-638319a7382e5e4a566f453e02bf79b3893216664ef98f81f6b393ea4238ea76
importance: 2
confidence: 1
---
# Summary

The agent queried the tool description for 'image_generate' to understand its interface and capabilities. This information is necessary to correctly structure requests for generating or editing images.

## Facts
- Tool name: image_generate
- Supports text-to-image and image-to-image (via image_url)
- Parameters: prompt (required), aspect_ratio (landscape, square, portrait), image_url, reference_image_urls (up to 9), upscale (boolean)
- Returns a URL or absolute file path in the 'image' field

## Concepts
- text-to-image
- image-to-image
- aspect ratio
- upscaling

_Importance: 2 · Confidence: 1_
