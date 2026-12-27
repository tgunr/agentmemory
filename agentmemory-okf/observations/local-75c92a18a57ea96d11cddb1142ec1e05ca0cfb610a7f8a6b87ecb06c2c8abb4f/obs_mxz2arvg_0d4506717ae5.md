---
type: CommandRun
title: Inspected Hermes configuration and system prompt state
description: Python script queried config YAML files and SQLite state.db in ~/.hermes
resource: agentmemory://observation/obs_mxz2arvg_0d4506717ae5
tags: ["configuration introspection", "SQLite database inspection", "YAML config parsing", "MCP tool system prompts", "commandrun"]
timestamp: 2026-12-22T18:53:25.276205+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A diagnostic Python one-liner ran inside ~/.hermes to compare active config vs profile-default config and inspect the latest system prompt from state.db. It confirmed the docmost MCP tool is heavily referenced in the active prompt while cloudflare is absent, and captured the prompt's trailing tool definitions including whiteboard_propose.

## Facts
- Active model config: default subquadratic/subq-savant-1.5, provider custom:kilocode, base_url https://api.kilo.ai/api/gateway, api_mode chat_completions
- Profile default model: kilo-auto/free, provider kilocode, context_length 256000
- Most recent system prompt contains mcp__docmost__ 11 times; mcp__cloudflare__ not present
- Prompt tail describes whiteboard_propose tool with board parameter and delegation_backend default
- Command exited 0 with no error; script execution via heredoc was auto-approved by a saved user 'always' approval

## Concepts
- configuration introspection
- SQLite database inspection
- YAML config parsing
- MCP tool system prompts

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
