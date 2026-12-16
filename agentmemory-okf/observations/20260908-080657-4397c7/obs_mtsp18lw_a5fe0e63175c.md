---
type: discovery
title: Explore model storage locations
description: Checking /Volumes/AI/models/ and /Volumes/AI/ contents
resource: agentmemory://observation/obs_mtsp18lw_a5fe0e63175c
tags: ["file system exploration", "model storage", "external volumes", "discovery"]
timestamp: 2026-09-08T13:16:38.958193+00:00
source: agentmemory
session_id: 20260908_080657_4397c7
importance: 3
confidence: 1
---
# Summary

The user attempted to locate model files by inspecting the /Volumes/AI/ mount point. The investigation revealed that models are stored in /Volumes/AI/models and other specialized directories like /Volumes/AI/ollama and /Volumes/AI/LMStudio.

## Facts
- /Volumes/AI/models/ does not exist directly under /Volumes/AI/
- Found directory: /Volumes/AI/models
- /Volumes/AI/models/ contains: macmlx, ModelTemplate, ModelTests, templates, sara.modelfile, sarah.json, sarah.modelfile
- /Volumes/AI/ contains various AI-related directories: agentmemory, hf-diffusion-models, LMStudio, ollama, models, and prompts

## Concepts
- file system exploration
- model storage
- external volumes

## Files
- `/Volumes/AI/models/sara.modelfile`
- `/Volumes/AI/models/sarah.json`
- `/Volumes/AI/models/sarah.modelfile`

_Importance: 3 · Confidence: 1_
