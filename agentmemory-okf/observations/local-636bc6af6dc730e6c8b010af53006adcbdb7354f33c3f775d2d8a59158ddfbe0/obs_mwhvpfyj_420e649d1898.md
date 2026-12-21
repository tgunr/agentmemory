---
type: discovery
title: Hermes Agent skill: setup, CLI, and extension guide
description: Skill documentation for Nous Research's open-source agent framework.
resource: agentmemory://observation/obs_mwhvpfyj_420e649d1898
tags: ["Hermes Agent", "agent skills", "CLI setup and configuration", "provider-agnostic LLM integration", "multi-platform gateway", "profiles", "memory backends", "plugins and MCP integration", "discovery"]
timestamp: 2026-11-15T13:37:05.031242+00:00
source: agentmemory
session_id: local-636bc6af6dc730e6c8b010af53006adcbdb7354f33c3f775d2d8a59158ddfbe0
importance: 4
confidence: 1
---
# Summary

Retrieved the Hermes Agent skill v2.1.0, which covers setup, configuration, CLI usage, multi-agent spawning, and extension points for Nous Research's open-source agent framework. It is useful as operational reference for installing, configuring, and using Hermes, but the captured CLI reference is incomplete after the chat model flag.

## Facts
- Skill name hermes-agent, version 2.1.0, author Hermes Agent + Teknium, license MIT, platforms linux, macos, windows.
- Hermes Agent is an open-source AI agent framework by Nous Research that runs in terminals, messaging platforms, and IDEs and works with any LLM provider, including OpenRouter, Anthropic, OpenAI, DeepSeek, local models, and 15+ others; it runs on Linux, macOS, and WSL.
- Core features include self-improving skills, persistent memory with pluggable backends such as built-in, Honcho, and Mem0, a multi-platform gateway for Telegram, Discord, Slack, WhatsApp, Signal, Matrix, Email, and 10+ other platforms, provider-agnostic model and provider swapping with credential pools, isolated profiles, and extensibility via plugins, MCP servers, custom tools, webhook triggers, and cron scheduling.
- Quick-start commands include curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash for install, hermes for interactive chat, hermes chat -q for single query, hermes setup, hermes model, and hermes doctor.
- Global CLI flags include --version/-V, --resume/-r SESSION, --continue/-c [NAME], --worktree/-w, --skills/-s SKILL, --profile/-p NAME, --yolo, and --pass-session-id; no subcommand defaults to chat.
- Chat options include -q/--query TEXT and -m/--model MODE; the skill output was truncated after the model flag, so later CLI details are not captured.
- Related skills are claude-code, codex, and opencode; documentation is at https://hermes-agent.nousresearch.com/docs/ and the repo is https://github.com/NousResearch/hermes-agent.

## Concepts
- Hermes Agent
- agent skills
- CLI setup and configuration
- provider-agnostic LLM integration
- multi-platform gateway
- profiles
- memory backends
- plugins and MCP integration
- multi-agent spawning

_Importance: 4 · Confidence: 1_
