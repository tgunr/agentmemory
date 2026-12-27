---
type: FileRead
title: Read Hermes config.yaml (lines 588-647)
description: Inspected model, network, onboarding, and platform toolset settings
resource: agentmemory://observation/obs_muuvc34p_eb0a9c09b08c
tags: ["Hermes agent configuration", "model provider kilocode", "platform toolsets", "fileread"]
timestamp: 2026-10-05T06:28:17.493996+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 2
confidence: 1
---
# Summary

Read a mid-section of the Hermes agent configuration file. It confirms the active model provider and gateway, caching and onboarding settings, and the per-platform toolset assignments. The read was truncated at line 647 with 1200 total lines.

## Facts
- Model provider is kilocode using https://api.kilo.ai/api/gateway with default model kilo-auto/free and api_mode chat_completions
- API key sourced from ${KILOCODE_API_KEY} environment variable
- model_catalog is disabled
- network.force_ipv4 is false
- onboarding seen flags: busy_input_prompt, openclaw_residue_cleanup, tool_progress_prompt all true
- openrouter min_coding_score 0.65, response_cache enabled with 300s TTL
- platform_toolsets.cli enables browser, clarify, code_execution, computer_use, connections, context_engine, cronjob, delegation, file, kanban, memory, session_search, skills, terminal, vision, web
- discord, homeassistant, qqbot, signal, slack have dedicated toolsets; google_chat and teams are empty; telegram entry present but truncated

## Concepts
- Hermes agent configuration
- model provider kilocode
- platform toolsets

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
