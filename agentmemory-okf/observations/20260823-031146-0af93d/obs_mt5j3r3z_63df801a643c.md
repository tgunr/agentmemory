---
type: FileRead
title: Loaded hermes-agent skill documentation
description: Skill view of hermes-agent v2.1.0 (CLI, gateway, multi-agent spawning, configuration)
resource: agentmemory://observation/obs_mt5j3r3z_63df801a643c
tags: ["Hermes Agent", "skill system", "multi-agent spawning", "CLI reference", "persistent memory", "provider-agnostic LLM configuration", "multi-platform gateway", "profiles", "fileread"]
timestamp: 2026-08-23T08:11:56.531678+00:00
source: agentmemory
session_id: 20260823_031146_0af93d
importance: 3
confidence: 1
---
# Summary

The agent loaded the hermes-agent skill document to learn how to configure, extend, and operate Hermes Agent. The retrieved content covers the framework's architecture (skills, persistent memory, multi-platform gateway, profiles, provider-agnostic model support) and the CLI reference including global flags and install commands. This provides the reference needed for setup, troubleshooting, or spawning additional multi-agent instances.

## Facts
- Skill name: hermes-agent, version 2.1.0, author "Hermes Agent + Teknium", license MIT, platforms linux/macos/windows
- Description: "Configure, extend, or contribute to Hermes Agent."
- Tags: hermes, setup, configuration, multi-agent, spawning, cli, gateway, development; related skills: claude-code, codex, opencode
- Homepage: https://github.com/NousResearch/hermes-agent; docs at https://hermes-agent.nousresearch.com/docs/
- Hermes Agent is an open-source AI agent framework by Nous Research, comparable to Claude Code, Codex, and OpenClaw; runs on Linux, macOS, and WSL, works with any LLM provider (OpenRouter, Anthropic, OpenAI, DeepSeek, local models, 15+ others)
- Differentiators: self-improving via persisted skills, persistent memory across sessions with pluggable backends (built-in, Honcho, Mem0), multi-platform gateway (Telegram, Discord, Slack, WhatsApp, Signal, Matrix, Email, 10+), provider-agnostic with credential pools rotating API keys, profiles for isolated instances, extensibility via plugins/MCP servers/custom tools/webhooks/cron
- Install: curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
- Common commands: hermes (interactive chat), hermes chat -q "..." (single query), hermes setup, hermes model, hermes doctor, hermes --version
- Global flags: --version/-V, --resume/-r SESSION, --continue/-c [NAME], --worktree/-w (isolated git worktree for parallel agents), --skills/-s SKILL, --profile/-p NAME, --yolo (skip dangerous command approval), --pass-session-id; no subcommand defaults to chat
- Chat flags include -q/--query TEXT for non-interactive single query and -m/--model

## Concepts
- Hermes Agent
- skill system
- multi-agent spawning
- CLI reference
- persistent memory
- provider-agnostic LLM configuration
- multi-platform gateway
- profiles

## Files
- `hermes-agent (skill)`

_Importance: 3 · Confidence: 1_
