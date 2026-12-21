---
type: CommandRun
title: Audit of hardcoded secrets in Hermes configs vs ~/.hermes/.env
description: Python heredoc script compares literal MCP env/header secrets in global and per-profile config.yaml against .env values
resource: agentmemory://observation/obs_mtbfaj0x_58a74bbb2e61
tags: ["secret migration to .env", "config.yaml secret audit", "dotenv_values / python-dotenv", "MCP server env and header credentials", "per-profile Hermes configuration", "${VAR} environment variable substitution", "commandrun"]
timestamp: 2026-08-27T11:11:51.080075+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 6
confidence: 1
---
# Summary

A verification script audited every Hermes config (global and per-profile) for hardcoded secret literals and compared them against ~/.hermes/.env. Nearly all MCP server env secrets already match a same-named .env entry, but three rows need a decision: the cloudflare MCP header Authorization and web.password in both the GLOBAL config and the develop profile have no corresponding entry in .env. This identifies the remaining candidates for migration to ${VAR} substitution.

## Facts
- Script scans ~/.hermes/config.yaml (labeled GLOBAL) plus ~/.hermes/profiles/*/config.yaml (profile dir names used as labels: ai, cc, default, develop, ollama, ...)
- Uses python-dotenv dotenv_values on ~/.hermes/.env and yaml.safe_load on each config
- Regex SECRET_KEY_RE matches keys containing api_key, api_token, api-key, secret, password, token, authorization, bearer, access_token, client_secret (case-insensitive)
- Values starting with "${" are treated as already-templated and skipped
- Checks mcp_servers.*.env and mcp_servers.*.headers, plus web.password (mapped to HERMES_WEB_PASSWORD) and providers.kilocode.api_key (value-matched against KILOCODE_API_KEY / KILO_API_KEY)
- MATCH results for agentmemory.env.AGENTMEMORY_SECRET, brave-search.env.BRAVE_API_KEY, atlassian.env.CONFLUENCE_API_TOKEN, atlassian.env.JIRA_API_TOKEN, redmine.env.REDMINE_API_KEY, docmost.env.DOCMOST_PASSWORD, zen.env.{GEMINI,OPENAI,XAI,OPENROUTER}_API_KEY across GLOBAL, ai, cc, default, develop, ollama profiles
- GLOBAL providers.kilocode.api_key resolves to KILOCODE_API_KEY and MATCHes
- Flagged problems: GLOBAL cloudflare.headers.Authorization -> KEY-MISSING-in-.env (literal secret with no same-named env var), GLOBAL web.password -> HERMES_WEB_PASSWORD KEY-MISSING-in-.env, develop web.password -> HERMES_WEB_PASSWORD KEY-MISSING-in-.env
- Output was truncated mid-way (ollama profile listing), so additional profiles' results are unknown
- No secret values were printed — only key paths and status

## Concepts
- secret migration to .env
- config.yaml secret audit
- dotenv_values / python-dotenv
- MCP server env and header credentials
- per-profile Hermes configuration
- ${VAR} environment variable substitution

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/.env`
- `~/.hermes/profiles/*/config.yaml`

_Importance: 6 · Confidence: 1_
