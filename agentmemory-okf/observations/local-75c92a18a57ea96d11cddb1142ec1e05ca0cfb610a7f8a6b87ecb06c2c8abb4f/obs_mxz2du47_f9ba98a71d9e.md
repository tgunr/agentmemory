---
type: CommandRun
title: Queried latest Hermes system prompt from SQLite state.db
description: Inspected the stored system prompt's tool inventory section
resource: agentmemory://observation/obs_mxz2du47_f9ba98a71d9e
tags: ["SQLite", "Hermes system prompt", "MCP tools", "commandrun"]
timestamp: 2026-12-22T18:55:48.151499+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 2
confidence: 1
---
# Summary

A Python snippet queried the latest Hermes system prompt stored in SQLite and printed portions around the tool inventory. The result confirmed the 20 zen MCP tools and exposed an adjacent whiteboard_read description plus delegation backend information.

## Facts
- Command ran successfully against ~/.hermes/state.db with exit code 0.
- Selected the most recent row from system_prompts.
- Found the "zen tools (20):" section in the prompt.
- The listed zen tools are: analyze, apilookup, challenge, chat, clink, codereview, consensus, debug, docgen, get_prompt, list_prompts, listmodels, planner, precommit, refactor, secaudit, testgen, thinkdeep, tracer, version.
- Output also included a whiteboard_read tool description and a delegation_backend marker.

## Concepts
- SQLite
- Hermes system prompt
- MCP tools

## Files
- `~/.hermes/state.db`

_Importance: 2 · Confidence: 1_
