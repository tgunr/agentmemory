---
type: discovery
title: reminders-kanban plugin catalog metadata inspected
description: Hermes plugin version 0.1.0-beta.8 read via terminal cat/grep
resource: agentmemory://observation/obs_mxu4vkn4_db79100736a0
tags: ["plugin catalog", "Hermes plugin", "reminders-kanban", "pre_llm_call hook", "tool_execution middleware", "macOS", "discovery"]
timestamp: 2026-12-19T08:06:44.032302+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 3
confidence: 1
---
# Summary

The agent read reminders-kanban.yaml from the plugin catalog and grepped the settings section of the plugin's plugin.yaml via terminal. The inspection confirmed this is a community, macOS-only Hermes plugin that turns Apple Reminders lists into a Kanban board, exposing two tools, a pre_llm_call hook, and tool_execution middleware, with no settings currently defined.

## Facts
- Plugin: reminders-kanban, title "Apple Reminders Kanban", version 0.1.0-beta.8, repo https://github.com/nicolasdmolina/hermes-reminders-kanban-plugin, sha eea8baeabe2c9360def926eab2b39170f9e1ce48
- Maintainer: nicolasdmolina, tier: community, category: desktop, requires_hermes: >=0.23.6, platform: macos only
- Provides tools: reminders_kanban_finish, reminders_kanban_ask; hooks: pre_llm_call; middleware: tool_execution; requires_env: []
- Known issues: needs Xcode Command Line Tools and macOS Reminders permission; clean-account setup and iPhone-to-Mac iCloud sync unverified
- No telemetry or self-update; subprocesses use minimal environment without inherited provider credentials
- plugin.yaml settings section grep returned empty output

## Concepts
- plugin catalog
- Hermes plugin
- reminders-kanban
- pre_llm_call hook
- tool_execution middleware
- macOS

## Files
- `/home/davec/.hermes/hermes-agent/plugin-catalog/reminders-kanban.yaml`
- `/home/davec/.hermes/plugins/reminders-kanban/plugin.yaml`

_Importance: 3 · Confidence: 1_
