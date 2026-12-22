---
type: Observation
title: Retrieved Hermes Agent skill documentation
description: Loaded skill for configuring and extending Hermes Agent v2.1.0
resource: agentmemory://observation/obs_mt5gtjen_b72bf9e10d2b
tags: ["Hermes Agent framework", "agent skills", "CLI configuration", "LLM provider abstraction", "persistent memory backends", "multi-platform gateway", "profiles and isolated sessions", "plugins MCP servers cron and webhooks", "observation"]
timestamp: 2026-08-23T07:08:00.760925+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 3
confidence: 1
---
# Summary

The agent loaded the hermes-agent skill to understand how to configure, extend, or contribute to the Hermes Agent framework. The skill documents setup commands, CLI flags, provider flexibility, persistent memory, multi-platform gateways, profiles, and extensibility. The captured reference is useful for Hermes workflow and troubleshooting, though the CLI output ended before the full chat reference.

## Facts
- Skill hermes-agent version 2.1.0 is authored by Hermes Agent and Teknium, licensed MIT, and covers configuring, extending, or contributing to Hermes Agent; related skills are claude-code, codex, and opencode.
- Hermes Agent is an open-source AI agent framework by Nous Research that runs in terminals, messaging platforms, and IDEs, similar in category to Claude Code, Codex, and OpenClaw; it supports many LLM providers including OpenRouter, Anthropic, OpenAI, DeepSeek, local models, and 15+ others on Linux, macOS, and WSL.
- Key features include self-improving skills saved as reusable procedure documents, persistent memory across sessions with pluggable backends such as built-in, Honcho, and Mem0, and a multi-platform gateway for Telegram, Discord, Slack, WhatsApp, Signal, Matrix, Email, and 10+ other platforms with full tool access.
- The framework is provider-agnostic with automatic credential pools that rotate across multiple API keys, supports profiles for isolated configs, sessions, skills, and memory, and is extensible through plugins, MCP servers, custom tools, webhook triggers, cron scheduling, and the Python ecosystem.
- Quick start commands are curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash for installation, hermes for interactive chat, hermes chat -q for a single non-interactive query, hermes setup, hermes model, and hermes doctor.
- Global CLI flags include --version or -V, --resume or -r SESSION, --continue or -c [NAME], --worktree or -w for isolated git worktree parallel agents, --skills or -s SKILL to preload comma-separated or repeated skills, --profile or -p NAME, --yolo to skip dangerous command approval, and --pass-session-id to include the session ID in the system prompt.
- No subcommand defaults to chat; the chat command begins with -q or --query TEXT for a single non-interactive query and -m or --model MODE, but the tool response was truncated immediately after that point.
- Skill metadata links to the GitHub repository https://github.com/NousResearch/hermes-agent and documentation at https://hermes-agent.nousresearch.com/docs/.

## Concepts
- Hermes Agent framework
- agent skills
- CLI configuration
- LLM provider abstraction
- persistent memory backends
- multi-platform gateway
- profiles and isolated sessions
- plugins MCP servers cron and webhooks

_Importance: 3 · Confidence: 1_
