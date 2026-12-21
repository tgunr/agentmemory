---
type: discovery
title: Devops skill catalog returned 10 skills
description: skills_list with category devops succeeded and returned 10 available skills
resource: agentmemory://observation/obs_muci9ki9_bc661508b0d0
tags: ["skill discovery", "devops", "Hermes Kanban", "reverse proxy debugging", "MCP server relocation", "shell command patterns", "SDLC review", "discovery"]
timestamp: 2026-09-22T10:02:33.871468+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 2
confidence: 1
---
# Summary

The skills_list tool queried the devops category and returned a successful result containing 10 skills. These cover Docmost password resets, Hermes cron and plugin issues, Kanban orchestration and workers, MCP server relocation, reverse proxy 503/502 troubleshooting, SDLC review, and shell command patterns. The result indicates that skill_view(name) should be used to retrieve full skill content, tags, and linked files.

## Facts
- skills_list(category='devops') returned success true, categories ['devops'], count 10, and a hint to use skill_view(name) for full content, tags, and linked files.
- docmost-password-reset resets a Docmost password in Postgres using a container bcrypt.
- hermes-cron-troubleshooting fixes Hermes cron jobs that error or stop firing.
- hermes-plugin-management enables/disables Hermes plugins and fixes false doctor errors.
- kanban-orchestrator is a decomposition playbook with anti-temptation rules for an orchestrator profile routing work through Kanban; the do-not-do-the-work-yourself rule and basic lifecycle are auto-injected into every kanban worker system prompt, while this skill is the deeper playbook for the orchestrator role.
- kanban-worker covers pitfalls, examples, and edge cases for Hermes Kanban workers; the lifecycle is auto-injected as KANBAN_GUIDANCE from agent/prompt_builder.py, and this skill provides deeper detail on specific scenarios.
- mcp-server-relocation relocates TCC-blocked MCP servers to ~/MCP_Local.
- reverse-proxy-debug diagnoses subdomain/reverse-proxy outages causing 503/502.
- reverse-proxy-triage diagnoses a proxied host 503 by tracing NAT to proxy to backend.
- sdlc-review reviews Kanban handoffs and routes verified outcomes.
- shell-command-patterns notes a hardline blocklist and suggests writing a command to a file and running it with bash.

## Concepts
- skill discovery
- devops
- Hermes Kanban
- reverse proxy debugging
- MCP server relocation
- shell command patterns
- SDLC review

_Importance: 2 · Confidence: 1_
