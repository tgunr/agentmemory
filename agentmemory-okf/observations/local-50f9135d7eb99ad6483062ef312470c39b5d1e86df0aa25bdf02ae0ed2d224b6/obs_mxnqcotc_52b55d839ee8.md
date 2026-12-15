---
type: CommandRun
title: Update Hermes provider configurations
description: Python script to inject OpenAI and Anthropic settings into YAML configs
resource: agentmemory://observation/obs_mxnqcotc_52b55d839ee8
tags: ["YAML configuration", "LLM provider setup", "Hermes config", "commandrun"]
timestamp: 2026-12-14T20:33:31.296184+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 6
confidence: 1
---
# Summary

A Python script was executed via terminal to programmatically update the Hermes configuration files. It inserted provider definitions for OpenAI and Anthropic into both the main config and the free profile config.

## Facts
- Modified /Users/davec/.hermes/config.yaml
- Modified /Users/davec/.hermes/profiles/free/config.yaml
- Set OpenAI default model to gpt-4o
- Set Anthropic default model to claude-3-7-sonnet-20250210

## Concepts
- YAML configuration
- LLM provider setup
- Hermes config

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/free/config.yaml`

_Importance: 6 · Confidence: 1_
