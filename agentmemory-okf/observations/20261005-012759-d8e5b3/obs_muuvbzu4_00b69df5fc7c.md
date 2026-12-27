---
type: FileRead
title: Hermes config.yaml MCP/memory/MOA sections
description: /Users/davec/.hermes/config.yaml lines 460-587
resource: agentmemory://observation/obs_muuvbzu4_00b69df5fc7c
tags: ["MCP server configuration", "memory provider", "mixture of agents (MOA)", "YAML config", "fileread"]
timestamp: 2026-10-05T06:28:13.223793+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 4
confidence: 1
---
# Summary

Read a slice of the Hermes config showing MCP server definitions, memory settings, and MOA (mixture-of-agents) configuration. Most MCP servers are disabled except iMCP; memory is enabled with builtin provider; MOA runs free-mix preset with kilo-auto/free aggregator and several free reference models.

## Facts
- MCP servers configured: huggingface (url), iMCP (enabled, /Applications/iMCP.app/Contents/MacOS/imcp-server), ollama-router (disabled, python3, OLLAMA_HOST http://localhost:11434), paypal (disabled oauth), puppeteer (disabled npx), redmine (REDMINE_URL http://pve.local:3000, REDMINE_API_KEY env), robinhood (disabled oauth), stripe (disabled oauth), zen (disabled python server with many env vars)
- memory: provider builtin, memory_enabled true, flush_min_turns 6, memory_char_limit 4096, nudge_interval 10, user_char_limit 1375, user_profile_enabled true, write_approval false
- moa: enabled true, default_preset free-mix, fanout user_turn, aggregator kilo-auto/free via kilocode, degraded_reference_policy loud
- moa presets: all-free-cloud (disabled), default (reference gpt-5.5 openai-codex + deepseek/deepseek-v4-pro openrouter), free-mix (enabled, references stepfun/step-3.7-flash nous, meituan/longcat-2.5-preview nous, kilo-auto/free kilocode)
- Only iMCP and (implicitly) huggingface appear enabled among listed MCP servers; redmine has no explicit enabled flag shown

## Concepts
- MCP server configuration
- memory provider
- mixture of agents (MOA)
- YAML config

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
