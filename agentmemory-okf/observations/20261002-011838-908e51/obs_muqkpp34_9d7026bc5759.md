---
type: Search
title: Search for "kanban_decomposer" across hermes-agent repo
description: Found 202 matches spanning UI config, CLI docs, and feature docs
resource: agentmemory://observation/obs_muqkpp34_9d7026bc5759
tags: ["Kanban decomposer", "Auxiliary LLM model configuration", "Task decomposition", "Orchestrator-driven path", "看板分解器", "search"]
timestamp: 2026-10-02T06:19:51.997397+00:00
source: agentmemory
session_id: 20261002_011838_908e51
importance: 4
confidence: 1
---
# Summary

Search for "kanban_decomposer" returned 202 matches across the repository. The key locations include the web UI model configuration page, CLI command documentation (Chinese translation), and kanban feature docs. The decomposer is an auxiliary LLM used to split triage tasks into subtask graphs routed to expert profiles, with automatic execution on scheduler ticks.

## Facts
- ModelsPage.tsx line 63 registers "kanban_decomposer" auxiliary model key with label "Kanban Decomposer" and hint "Task decomposition"
- Chinese docs describe `decompose` command using auxiliary.kanban_decomposer config for task decomposition into subtask graphs routed to profiles
- Decomposer is orchestrator-driven path; falls back to specify-style single task promotion when LLM decides task isn't splittable
- Auto-decompose runs on each scheduler tick when kanban.auto_decompose is true (default)
- Decompose is accessible via CLI, gateway platforms, and POST /api/plugins/kanban/tasks/:id/decompose

## Concepts
- Kanban decomposer
- Auxiliary LLM model configuration
- Task decomposition
- Orchestrator-driven path
- 看板分解器

## Files
- `web/src/pages/ModelsPage.tsx`
- `website/i18n/zh-Hans/docusaurus-plugin-content-docs/current/reference/cli-commands.md`
- `website/i18n/zh-Hans/docusaurus-plugin-content-docs/current/user-guide/features/kanban-tutorial.md`
- `website/i18n/zh-Hans/docusaurus-plugin-content-docs/current/user-guide/features/kanban.md`

_Importance: 4 · Confidence: 1_
