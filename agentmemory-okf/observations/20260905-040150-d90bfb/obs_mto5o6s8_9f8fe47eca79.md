---
type: Observation
title: Loaded hermes-agent skill v2.1.0
description: Reference skill for configuring, extending, or contributing to Hermes Agent (Nous Research)
resource: agentmemory://observation/obs_mto5o6s8_9f8fe47eca79
tags: ["Hermes Agent framework", "agent skills", "persistent memory backends", "multi-agent spawning", "CLI gateway", "provider-agnostic LLM integration", "profiles", "MCP servers and plugins", "observation"]
timestamp: 2026-09-05T09:03:32.692879+00:00
source: agentmemory
session_id: 20260905_040150_d90bfb
importance: 3
confidence: 1
---
# Summary

The agent loaded the hermes-agent skill to understand how to configure, extend, or contribute to the Hermes Agent framework. The skill documentation covers installation, CLI usage, and Hermes's core architecture (skills, memory, multi-platform gateway, profiles), which is useful context for any subsequent work in this environment.

## Facts
- Skill name is hermes-agent, version 2.1.0, author "Hermes Agent + Teknium", license MIT, tags include hermes, setup, configuration, multi-agent, spawning, cli, gateway, development.
- Hermes Agent is an open-source AI agent framework by Nous Research, comparable to Claude Code, Codex, and OpenClaw; supports any LLM provider (OpenRouter, Anthropic, OpenAI, DeepSeek, local models, 15+ others) and runs on Linux, macOS, and WSL.
- Key differentiators: self-improving skills stored as reusable documents, persistent memory across sessions with pluggable backends (built-in, Honcho, Mem0, and more), multi-platform gateway (Telegram, Discord, Slack, WhatsApp, Signal, Matrix, Email and 10+ others), provider-agnostic with credential pool rotation, profiles for isolated multi-instance configs, and extensibility via plugins, MCP servers, custom tools, webhooks, and cron.
- Quick start: install via curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash; run hermes for interactive chat, hermes chat -q for single query, hermes setup for wizard, hermes model to change provider, hermes doctor for health checks.
- Global flags: --version/-V, --resume/-r SESSION, --continue/-c [NAME], --worktree/-w (isolated git worktree mode for parallel agents), --skills/-s SKILL, --profile/-p NAME, --yolo, --pass-session-id; no subcommand defaults to chat.
- Docs hosted at https://hermes-agent.nousresearch.com/docs/; related skills include claude-code, codex, opencode.

## Concepts
- Hermes Agent framework
- agent skills
- persistent memory backends
- multi-agent spawning
- CLI gateway
- provider-agnostic LLM integration
- profiles
- MCP servers and plugins

_Importance: 3 · Confidence: 1_
