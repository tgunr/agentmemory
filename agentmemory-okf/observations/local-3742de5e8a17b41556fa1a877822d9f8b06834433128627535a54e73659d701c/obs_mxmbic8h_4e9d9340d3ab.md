---
type: discovery
title: tool_describe returns image_generate schema
description: post_tool_call hook output, status ok
resource: agentmemory://observation/obs_mxmbic8h_4e9d9340d3ab
tags: ["image generation tool", "tool introspection", "image-to-image editing", "discovery"]
timestamp: 2026-12-13T20:50:14.513737+00:00
source: agentmemory
session_id: local-3742de5e8a17b41556fa1a877822d9f8b06834433128627535a54e73659d701c
importance: 3
confidence: 1
---
# Summary

The agent invoked tool_describe to introspect the image_generate tool, retrieving its full parameter schema. The tool supports text-to-image generation and image-to-image editing with optional reference images and upscaling, returning results via an image field. The call completed successfully in 785ms with no errors.

## Facts
- tool_name: tool_describe, tool_input names: ["image_generate"]
- image_generate parameters: prompt (required string), aspect_ratio (landscape/square/portrait, default landscape), image_url, reference_image_urls (max 9), upscale (boolean)
- Returns result in image field as URL or absolute file path; supports text-to-image and image-to-image editing
- duration_ms: 785, is_error: false, error_message: null

## Concepts
- image generation tool
- tool introspection
- image-to-image editing

_Importance: 3 · Confidence: 1_
