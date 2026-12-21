---
type: discovery
title: Xcode 27 external agent integration via ACP and MCP bridge
description: Skill view for xcode-agents covering Kilo, Claude, Codex, and Gemini setup
resource: agentmemory://observation/obs_muci9qoo_422ad71cab53
tags: ["Xcode 27 agent integration", "Agent Client Protocol (ACP)", "MCP bridge / xcrun mcpbridge", "Kilo CLI", "API key configuration", "OAuth session reuse", "Xcode Intelligence Agents panel", "discovery"]
timestamp: 2026-09-22T10:02:41.878707+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 6
confidence: 1
---
# Summary

The skill explains how to connect external coding agents to Xcode 27 either inside the IDE through ACP or externally through the MCP bridge. Kilo requires manual registration and a correct executable path plus KILO_API_KEY, and its ACP server ignores the CLI OAuth session, which commonly triggers the Codex fallback. These details matter for diagnosing failed agent startup and avoiding misleading configuration indicators.

## Facts
- Xcode 27 supports two integration paths: in-IDE ACP agents registered under Settings → Intelligence → Agents → Add an Agent…, and external MCP clients connecting to Xcode's MCP server at `xcrun mcpbridge` over stdio.
- The MCP bridge exposes about 47 tools for build, run, test, devices, file edit, and issues, but external agents do not appear in Xcode's chat panel.
- Kilo is not a built-in provider; it must be registered manually for ACP or wired via MCP. `xcrun mcpbridge run-agent` only supports claude, codex, gemini, plus an internal UUID, so there is no `run-agent kilo`.
- For Kilo ACP, set the executable from `which kilo` (typically ~/.local/bin/kilo via npm or /opt/homebrew/bin/kilo via homebrew) and add a single argument `acp` as a bare word with no leading `--`, since `--acp` is silently ignored.
- The correct environment variable is `KILO_API_KEY` (plus optionally `KILO_ORG_ID`); `KILOCODE_API_KEY` is not referenced by the Kilo binary.
- The Kilo ACP server does not reuse the interactive CLI OAuth session in ~/.local/share/kilo/auth.json, so a browser-only login can cause Xcode to fail starting a session and fall back to "Get Codex to start conversation"; supply a raw Gateway API key instead.
- The `authMethods:[kilo-login]` entry is static advisory text and always present even when authenticated, so it is not a readiness gate or error indicator.
- A common trap is a version mismatch between installs, such as homebrew 7.3.41 versus npm 7.4.15, because Xcode launches the binary at the configured exact path; a stale second install may be used.
- After saving the agent configuration, Xcode must be restarted, and the post-restart panel picker may need to be used before the agent appears or works.

## Concepts
- Xcode 27 agent integration
- Agent Client Protocol (ACP)
- MCP bridge / xcrun mcpbridge
- Kilo CLI
- API key configuration
- OAuth session reuse
- Xcode Intelligence Agents panel

_Importance: 6 · Confidence: 1_
