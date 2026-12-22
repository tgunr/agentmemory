---
type: FileRead
title: Read browser_use_cli.py source code
description: Lines 300-365 of Hermes browser-use CLI tool
resource: agentmemory://observation/obs_mudtn700_bf8ea7871a7c
tags: ["browser automation CLI", "workspace management", "screenshot handling", "multimodal vision embeds", "profile isolation", "브라우저 자동화 CLI", "fileread"]
timestamp: 2026-09-23T08:08:51.502387+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 4
confidence: 1
---
# Summary

Read portion of browser_use_cli.py showing workspace directory management, screenshot detection, native vision screenshot embedding, and profile isolation logic. These functions support browser automation execution with per-task workspaces, multimodal screenshot results for vision models, and security isolation between multiplexed agent profiles.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tools/browser_use_cli.py
- Contains _workspace_dir() for stable per-task scratch directories under Hermes home cache
- Contains _find_screenshot() to locate screenshot paths from command stdout after exec start time
- Contains _native_screenshot_result() building multimodal tool results with vision-embedded image data URLs
- Contains _served_profile_tag() for profile isolation in multiplexed turns to prevent cross-profile browser handoff
- References uv tool install browser-use for CLI installation
- Uses vision_tools and vision_tools_history_budget modules for image resizing and embed size resolution

## Concepts
- browser automation CLI
- workspace management
- screenshot handling
- multimodal vision embeds
- profile isolation
- 브라우저 자동화 CLI

## Files
- `/Users/davec/.hermes/hermes-agent/tools/browser_use_cli.py`

_Importance: 4 · Confidence: 1_
