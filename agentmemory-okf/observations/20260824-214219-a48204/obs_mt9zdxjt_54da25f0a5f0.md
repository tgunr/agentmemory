---
type: Search
title: Listed 17+ skills in autonomous-ai-agents category
description: skills_list call for category "autonomous-ai-agents" returned success with truncated result set
resource: agentmemory://observation/obs_mt9zdxjt_54da25f0a5f0
tags: ["Hermes Agent skills", "skill discovery", "autonomous-ai-agents skill category", "MCP server configuration", "cross-profile skills", "Hermes session hygiene", "AgentMemory integration", "search"]
timestamp: 2026-08-26T10:58:50.006199+00:00
source: agentmemory
session_id: 20260824_214219_a48204
importance: 3
confidence: 1
---
# Summary

The agent enumerated the available skills in the autonomous-ai-agents category, confirming a large Hermes-focused skill library. The result gives the catalog of relevant Hermes operational skills (profiles, sessions, WebUI, cron, self-hosting, memory integration) for potential later invocation. The list was truncated, so the full category roster is not yet known.

## Facts
- Tool: skills_list with input {"category": "autonomous-ai-agents"}; returned success: true
- All returned skills share category "autonomous-ai-agents"
- Skills returned: agentmemory-hermes-integration, classify, conversation-archive, cross-profile-skills, desktop-ui-profile-pulse, hermes-agent, hermes-config-audit, hermes-cron, hermes-profile-sync, hermes-self-hosted, hermes-session-hygiene, hermes-session-recovery, hermes-webui, hermes-workspace-context, local-model-providers, mcp-router-guide, merge-reconciler, model-selection-routing
- Output was truncated mid-way through the model-selection-routing description, so additional skills may exist in this category
- agentmemory-hermes-integration covers session registration, title sync, secret resolution, and live-instance runtime health diagnostics
- classify uses the on-device FM to suggest which MCP servers to enable (SUGGEST-only, applies after user accepts)
- hermes-profile-sync and cross-profile-skills cover syncing MCP servers/skills across Hermes profiles via skills.external_dirs, plus duplicating global config.yaml mcp_servers and global skills/ into other profiles (cc, cnc, ai)
- hermes-session-hygiene documents quarterly cleanup of Hermes session stores with SQLite queries plus safety checks (backup, dangling-parent cleanup, AgentMemory liveness)
- hermes-webui references server.py on port 8787 (password discovery, auth, binding, env vars)
- local-model-providers covers Apple FM, llama.cpp, vLLM as OpenAI-compatible Hermes providers; mcp-router-guide covers MCP Router as master proxy with native web search and fallback tool usage
- Other skills: desktop-ui-profile-pulse (profile rail pulse/session states), hermes-config-audit, hermes-cron (inference-config drift), hermes-self-hosted (Debian/ZFS server + AgentMemory + gateway), hermes-session-recovery, hermes-workspace-context, merge-reconciler, hermes-agent

## Concepts
- Hermes Agent skills
- skill discovery
- autonomous-ai-agents skill category
- MCP server configuration
- cross-profile skills
- Hermes session hygiene
- AgentMemory integration

_Importance: 3 · Confidence: 1_
