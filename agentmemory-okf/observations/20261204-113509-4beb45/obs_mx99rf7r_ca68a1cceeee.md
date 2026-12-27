---
type: discovery
title: Loaded hermes-agent skill documentation
description: Skill view returned the Hermes Agent reference guide for Nous Research's open-source agent framework
resource: agentmemory://observation/obs_mx99rf7r_ca68a1cceeee
tags: ["Hermes Agent", "Nous Research", "skill-based memory", "persistent memory backends", "multi-agent profiles", "provider-agnostic LLM", "CLI gateway", "MCP servers", "discovery"]
timestamp: 2026-12-04T17:40:18.759813+00:00
source: agentmemory
session_id: 20261204_113509_4beb45
importance: 4
confidence: 1
---
# Summary

Retrieved the hermes-agent skill (v2.1.0) describing Nous Research's open-source agent framework and its configuration, multi-agent spawning, gateway, and extension capabilities. The document provides installation steps, CLI commands, and architectural overview useful for setting up or contributing to Hermes. It is reference material rather than a project code change.

## Facts
- Skill name hermes-agent, version 2.1.0, author Hermes Agent + Teknium, license MIT; tags include hermes, setup, configuration, multi-agent, spawning, cli, gateway, development.
- Hermes Agent is an open-source AI agent framework by Nous Research that runs in terminals, messaging platforms, and IDEs, in the same category as Claude Code, Codex, and OpenClaw; related skills are claude-code, codex, and opencode.
- Supports any LLM provider including OpenRouter, Anthropic, OpenAI, DeepSeek, local models, and 15+ others, on Linux, macOS, and WSL.
- Key capabilities: self-improving skills persisted as documents, persistent memory with pluggable backends (built-in, Honcho, Mem0 and more), a multi-platform gateway covering Telegram, Discord, Slack, WhatsApp, Signal, Matrix, Email, and 10+ other platforms, provider-agnostic operation with automatic credential pool rotation, isolated profiles, and extensibility via plugins, MCP servers, custom tools, webhooks, and cron scheduling.
- Quick start: install with curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash, run hermes for interactive chat, hermes chat -q "query" for a single query, hermes setup for the wizard, hermes model to change model/provider, and hermes doctor to check health.
- Global flags include --version/-V, --resume/-r SESSION, --continue/-c [NAME], --worktree/-w for isolated git worktree mode, and --skills/-s SKILL to preload skills; the CLI reference output was truncated.
- Documentation URL: https://hermes-agent.nousresearch.com/docs/

## Concepts
- Hermes Agent
- Nous Research
- skill-based memory
- persistent memory backends
- multi-agent profiles
- provider-agnostic LLM
- CLI gateway
- MCP servers
- agent framework

_Importance: 4 · Confidence: 1_
