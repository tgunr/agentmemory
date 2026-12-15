---
type: file_edit
title: Update Ollama troubleshooting skill documentation
description: Patching ollama-provider-troubleshooting skill documentation
resource: agentmemory://observation/obs_msacne7m_6d4452eca996
tags: ["Ollama model tagging", "model configuration troubleshooting", "template management", "file_edit"]
timestamp: 2026-08-01T12:30:24.174369+00:00
source: agentmemory
session_id: 20260801_071654_4d9478
importance: 5
confidence: 1
---
# Summary

The troubleshooting skill was updated to include a warning about a specific stale template that contains incorrect model naming. This prevents users from propagating invalid configuration lines into their live Ollama profiles.

## Facts
- Added warning about a stale template in `templates/ollama-profile-config.yaml` located in `~/.hermes/skills/...`
- The stale template incorrectly lists `qwen3-coder-python:128k` which does not have a valid base model.
- Users are warned not to copy the incorrect line from the stale template into live profile configs.

## Concepts
- Ollama model tagging
- model configuration troubleshooting
- template management

## Files
- `~/.hermes/skills/ollama-provider-troubleshooting/SKILL.md`
- `templates/ollama-profile-config.yaml`

_Importance: 5 · Confidence: 1_
