---
type: Observation
title: Loaded hermes-agent skill documentation
description: Skill view returned setup, configuration, CLI, and extension guidance for Hermes Agent
resource: agentmemory://observation/obs_mrwri2o7_0f5e0014172c
tags: ["Hermes Agent", "agent skills", "multi-agent spawning", "provider-agnostic LLM configuration", "persistent memory backends", "CLI reference", "profiles", "plugins and MCP servers", "observation"]
timestamp: 2026-07-23T00:17:23.707094+00:00
source: agentmemory
session_id: 20260717_072856_eb99fe
importance: 2
confidence: 1
---
# Summary

The agent loaded the hermes-agent skill to understand how to configure, extend, or contribute to Hermes Agent. The documentation describes an open-source Nous Research agent framework with skills, persistent memory, multi-platform gateways, provider-agnostic models, profiles, and a broad CLI. This context is useful for working with Hermes setups, spawning subagents, or troubleshooting commands.

## Facts
- Skill name hermes-agent, version 2.1.0, author Hermes Agent plus Teknium, MIT license, supported platforms Linux, macOS, and Windows.
- Hermes Agent is an open-source AI agent framework by Nous Research that runs in terminals, messaging platforms, and IDEs, and works with any LLM provider including OpenRouter, Anthropic, OpenAI, DeepSeek, and local models.
- Key features include self-improving skills, persistent memory with pluggable backends such as built-in, Honcho, and Mem0, a multi-platform gateway for Telegram, Discord, Slack, WhatsApp, Signal, Matrix, Email and more, provider-agnostic model swapping with credential pools, profiles for isolated instances, and extensibility via plugins, MCP servers, custom tools, webhooks, and cron scheduling.
- Quick-start commands are hermes for interactive chat, hermes chat -q for a single query, hermes setup, hermes model, and hermes doctor.
- Global flags include --version/-V, --resume/-r SESSION, --continue/-c NAME, --worktree/-w, --skills/-s SKILL, --profile/-p NAME, --yolo, and --pass-session-id; no subcommand defaults to chat.
- Documentation is at https://hermes-agent.nousresearch.com/docs/ and the repository is https://github.com/NousResearch/hermes-agent; related skills are claude-code, codex, and opencode.

## Concepts
- Hermes Agent
- agent skills
- multi-agent spawning
- provider-agnostic LLM configuration
- persistent memory backends
- CLI reference
- profiles
- plugins and MCP servers

_Importance: 2 · Confidence: 1_
