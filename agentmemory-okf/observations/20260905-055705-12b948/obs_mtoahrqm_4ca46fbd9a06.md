---
type: discovery
title: New Skill Created: hermes-preview-widgets
description: Protocol for building and deploying interactive HTML chat widgets
resource: agentmemory://observation/obs_mtoahrqm_4ca46fbd9a06
tags: ["HTML widget development", "CSS theming modes", "Design extraction", "In-place file updates", "hermes-preview-widgets", "discovery"]
timestamp: 2026-09-05T11:18:31.339285+00:00
source: agentmemory
session_id: 20260905_055705_12b948
importance: 7
confidence: 1
---
# Summary

A new skill 'hermes-preview-widgets' was registered to standardize how the agent creates interactive HTML previews. It defines strict protocols for theming, file management in /tmp, and design extraction from external URLs.

## Facts
- Widgets are built as single-file HTML artifacts in /tmp
- Updates should overwrite the same file path to ensure in-place rendering in chat
- Two theming modes: 'Blend into chat' (using CSS vars) or 'Standalone branded' (fixed palette)
- Includes a methodology for extracting palettes/fonts from external sites via curl and grep
- Deployment to external servers should be verified using curl -sI

## Concepts
- HTML widget development
- CSS theming modes
- Design extraction
- In-place file updates
- hermes-preview-widgets

_Importance: 7 · Confidence: 1_
