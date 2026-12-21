---
type: Search
title: Hermes Agent CLI provider and model invocation search
description: web_search for hermes agent invoke model CLI kilocode provider python client
resource: agentmemory://observation/obs_mxw1vk69_fdc3f6cf4381
tags: ["Hermes Agent CLI", "kilocode provider", "provider configuration", "search"]
timestamp: 2026-12-20T16:18:16.929470+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 5
confidence: 1
---
# Summary

A web_search was executed to locate Hermes Agent documentation for invoking models through the CLI with the kilocode provider. The results returned the CLI commands reference and LLM provider setup pages, showing that hermes model handles interactive provider selection while hermes chat --provider runs sessions, with kilocode configured through KILOCODE_API_KEY in ~/.hermes/.env.

## Facts
- web_search completed successfully in 911ms with status ok for task a6e7c928-02a0-49ff-99ff-3c796c031d9d
- Query searched: hermes agent invoke model CLI kilocode provider python client
- Hermes CLI uses hermes model for interactive provider and model selection, run from terminal not inside an active chat session
- hermes chat --provider <provider> --model <model> runs a chat session with the specified provider and model
- Provider kilocode is configured via KILOCODE_API_KEY in ~/.hermes/.env
- Supported providers include kilocode, openrouter, anthropic, openai-codex, copilot, deepseek, ollama-cloud, gemini, and many others
- Hermes client sends client=hermes-client-v<version> identification tag on Portal requests

## Concepts
- Hermes Agent CLI
- kilocode provider
- provider configuration

## Files
- `https://hermes-agent.lzw.me/docs/en/reference/cli-commands`
- `https://hermes-agent.nousresearch.com/docs/integrations/providers`

_Importance: 5 · Confidence: 1_
