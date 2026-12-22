---
type: Observation
title: Hermes Agent skill documentation loaded
description: Loaded skill guidance for configuring and extending Hermes Agent
resource: agentmemory://observation/obs_mtbjudvs_2e2aeedbaa01
tags: ["Hermes Agent", "AI agent framework", "CLI setup", "skills", "persistent memory", "multi-platform gateway", "provider-agnostic LLM providers", "MCP servers", "observation"]
timestamp: 2026-08-27T13:19:16.163735+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 3
confidence: 1
---
# Summary

The skill_view tool returned the hermes-agent skill documentation, providing setup, CLI, and extension guidance for Hermes Agent. This helps an agent configure Hermes, spawn or extend agents, troubleshoot issues, and contribute to the framework.

## Facts
- Skill hermes-agent is version 2.1.0, authored by Hermes Agent and Teknium, licensed MIT, with platforms linux, macos, and windows.
- Hermes Agent is an open-source AI agent framework by Nous Research that runs in terminals, messaging platforms, and IDEs, comparable to Claude Code, Codex, and OpenClaw.
- It supports any LLM provider including OpenRouter, Anthropic, OpenAI, DeepSeek, local models, and 15+ others, with provider-agnostic swaps, automatic credential-pool rotation, and Linux, macOS, and WSL support.
- Core capabilities include self-improving skills, persistent memory with pluggable backends such as built-in, Honcho, and Mem0, a multi-platform gateway for Telegram, Discord, Slack, WhatsApp, Signal, Matrix, Email, and 10+ other platforms, profiles, plugins, MCP servers, custom tools, webhook triggers, cron scheduling, and the Python ecosystem.
- Quick start includes installing with curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash, running hermes for interactive chat, hermes chat -q for a single query, hermes setup, hermes model, and hermes doctor.
- Global CLI flags include --version/-V, --resume/-r SESSION, --continue/-c [NAME], --worktree/-w, --skills/-s SKILL, --profile/-p NAME, --yolo, and --pass-session-id; no subcommand defaults to chat.
- Chat supports -q/--query for single non-interactive queries and -m/--model for model selection, with further chat details truncated in the observation.
- Related skills are claude-code, codex, and opencode; docs are at https://hermes-agent.nousresearch.com/docs/ and the source repo is https://github.com/NousResearch/hermes-agent.

## Concepts
- Hermes Agent
- AI agent framework
- CLI setup
- skills
- persistent memory
- multi-platform gateway
- provider-agnostic LLM providers
- MCP servers
- cron scheduling
- Nous Research

_Importance: 3 · Confidence: 1_
