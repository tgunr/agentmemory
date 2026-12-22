---
type: discovery
title: Loaded hermes-agent skill documentation (v2.1.0)
description: Skill describing Hermes Agent, an open-source autonomous agent framework by Nous Research
resource: agentmemory://observation/obs_mxvugvu3_c122bae80939
tags: ["Hermes Agent", "Nous Research agent framework", "agent skills", "multi-agent profiles", "provider-agnostic LLM routing", "CLI reference", "memory backends", "MCP servers / plugins", "discovery"]
timestamp: 2026-12-20T12:50:54.888954+00:00
source: agentmemory
session_id: local-37d5aff47d19ec008369397d3dff8f43141ca070fd72afddd6e244789bc8676e
importance: 3
confidence: 1
---
# Summary

The agent loaded the hermes-agent skill to understand how to configure, extend, or contribute to the Hermes Agent framework. The skill documented install/CLI commands, provider and platform flexibility, and its skills/memory/multi-agent architecture, which is useful context for any subsequent work involving Hermes configuration or spawning agents.

## Facts
- Hermes Agent is an open-source AI agent framework by Nous Research that runs in terminals, messaging platforms, and IDEs; comparable to Claude Code, Codex, and OpenClaw.
- It works with any LLM provider (OpenRouter, Anthropic, OpenAI, DeepSeek, local models, 15+ others) and runs on Linux, macOS, and WSL.
- Key features: self-improving skills persisted as reusable skill documents, persistent memory with pluggable backends (built-in, Honcho, Mem0), multi-platform gateway (Telegram, Discord, Slack, WhatsApp, Signal, Matrix, Email, 10+ others), provider-agnostic with credential pool rotation, isolated profiles, and extensibility via plugins, MCP servers, custom tools, webhooks, and cron.
- Install: curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash; default command `hermes` for chat, `hermes chat -q "query"` for single query, `hermes setup` wizard, `hermes model` to change provider/model, `hermes doctor` for health checks.
- CLI global flags include -V/--version, -r/--resume SESSION, -c/--continue [NAME], -w/--worktree for isolated git worktrees, -s/--skills SKILL, -p/--profile NAME, --yolo to skip dangerous command approval, --pass-session-id.
- Docs at https://hermes-agent.nousresearch.com/docs/; repo https://github.com/NousResearch/hermes-agent; related skills: claude-code, codex, opencode; license MIT, version 2.1.0.

## Concepts
- Hermes Agent
- Nous Research agent framework
- agent skills
- multi-agent profiles
- provider-agnostic LLM routing
- CLI reference
- memory backends
- MCP servers / plugins

_Importance: 3 · Confidence: 1_
