---
type: Search
title: FAL_KEY references found across hermes-agent codebase
description: search_files located 20 matches for FAL_KEY/FAL_API_KEY/get_secret(.FAL in Python files
resource: agentmemory://observation/obs_mtbk653b_48cbbd646501
tags: ["FAL_KEY", "environment variable authentication", "FAL.ai integration", "video generation plugin", "image generation tool", "search"]
timestamp: 2026-08-27T13:28:24.644970+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 3
confidence: 1
---
# Summary

A file search across the hermes-agent Python codebase identified 20 references to FAL_KEY, the environment variable used for FAL.ai authentication. The matches span image generation and video generation plugins, covering both credential resolution logic and user-facing error messages that instruct operators to export FAL_KEY when it is missing.

## Facts
- search_files found 20 total matches across 3 Python files in /Users/davec/.hermes/hermes-agent
- tool_backend_helpers.py lines 414, 421, 428: credential resolution via _scoped_credential("FAL_KEY") and get_env_value("FAL_KEY")
- image_generation_tool.py lines 742-1509: error messages and help text referencing missing FAL_KEY and setup instructions
- plugins/video_gen/fal/__init__.py lines 39-867: authentication docs, provider selection logic, and FAL backend availability checks using FAL_KEY

## Concepts
- FAL_KEY
- environment variable authentication
- FAL.ai integration
- video generation plugin
- image generation tool

## Files
- `/Users/davec/.hermes/hermes-agent/tools/tool_backend_helpers.py`
- `/Users/davec/.hermes/hermes-agent/tools/image_generation_tool.py`
- `/Users/davec/.hermes/hermes-agent/plugins/video_gen/fal/__init__.py`

_Importance: 3 · Confidence: 1_
