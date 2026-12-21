---
type: Observation
title: Loaded hermes-agent skill for Hermes Agent setup and extension
description: Skill v2.1.0 for configuring, extending, and contributing to Hermes Agent by Nous Research
resource: agentmemory://observation/obs_mtcn3ls8_c8be302552fc
tags: ["Hermes Agent", "Nous Research", "AI agent framework", "skills", "persistent memory", "multi-platform gateway", "provider-agnostic LLM providers", "CLI commands", "observation"]
timestamp: 2026-08-28T07:38:11.325761+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 3
confidence: 1
---
# Summary

The agent loaded the hermes-agent skill to configure, extend, or contribute to Hermes Agent, an open-source Nous Research framework. The skill documents self-improving skills, persistent memory, a multi-platform gateway, provider-agnostic models, profiles, and CLI commands. It is useful for setup, troubleshooting, spawning agents, and development, though the returned content was truncated mid-CLI-reference.

## Facts
- Skill hermes-agent version 2.1.0; author Hermes Agent + Teknium; license MIT; tags include hermes, setup, configuration, multi-agent, spawning, cli, gateway, and development; related skills are claude-code, codex, and opencode.
- Hermes Agent is an open-source AI agent framework by Nous Research for terminal, messaging platforms, and IDEs; it supports any LLM provider including OpenRouter, Anthropic, OpenAI, DeepSeek, local models, and 15+ others on Linux, macOS, and WSL.
- Core capabilities include self-improving skills, persistent memory with pluggable backends such as built-in, Honcho, and Mem0, a multi-platform gateway for Telegram, Discord, Slack, WhatsApp, Signal, Matrix, Email, and 10+ other platforms, provider-agnostic model switching with credential pools, profiles, plugins, MCP servers, custom tools, webhook triggers, and cron scheduling.
- Quick start: install via curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash; run hermes for interactive chat, hermes chat -q for a single query, hermes setup, hermes model, and hermes doctor.
- CLI global flags include --version/-V, --resume/-r SESSION, --continue/-c [NAME], --worktree/-w, --skills/-s SKILL, --profile/-p NAME, --yolo, and --pass-session-id; no subcommand defaults to chat.
- Chat flags observed include -q/--query for a single non-interactive query and -m/--model; returned skill content was truncated in the CLI reference.

## Concepts
- Hermes Agent
- Nous Research
- AI agent framework
- skills
- persistent memory
- multi-platform gateway
- provider-agnostic LLM providers
- CLI commands
- agent profiles
- plugins and MCP servers

_Importance: 3 · Confidence: 1_
