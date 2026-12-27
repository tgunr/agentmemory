---
type: CommandRun
title: Inspected hermes-agent project config in projects.yaml
description: Validated YAML and dumped hermes-agent profile settings
resource: agentmemory://observation/obs_mt9xfitp_2c6b2764d225
tags: ["YAML configuration", "project profiles", "hermes-agent", "commandrun"]
timestamp: 2026-08-26T10:04:05.003224+00:00
source: agentmemory
session_id: 20260826_042520_24540e
importance: 3
confidence: 1
---
# Summary

A Python one-liner was run to validate projects.yaml and inspect the hermes-agent project entry. It confirmed the YAML parses, listed all projects and their order, and printed hermes-agent's path, target repos, status/tags, and carried-over session count, with no leftover 'Hermes' project. This matters because it verifies the AI profile's project configuration after a rename/cleanup.

## Facts
- File: /Users/davec/.hermes/profiles/ai/projects.yaml loaded successfully via yaml.safe_load
- 8 projects listed: AgentMemory, hermes-agent, EXO, Comfy, MCP, Ollama, demo-workspace, demo2
- project_order matches the projects list order
- hermes-agent path: /Volumes/AI/ai/workspace/hermes-agent
- hermes-agent target_repos: ['/Users/davec/.hermes/hermes-agent', '/Users/davec/.hermes']
- hermes-agent status: active, tags: ['hermes', 'source', 'modifications']
- hermes-agent carries over 14 sessions
- No 'Hermes' entry remains in project names
- Command exit code: 0, no errors

## Concepts
- YAML configuration
- project profiles
- hermes-agent

## Files
- `/Users/davec/.hermes/profiles/ai/projects.yaml`

_Importance: 3 · Confidence: 1_
