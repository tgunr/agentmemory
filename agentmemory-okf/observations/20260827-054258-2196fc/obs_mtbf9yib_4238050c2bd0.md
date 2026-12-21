---
type: CommandRun
title: Scan of Hermes configs found hardcoded secrets in MCP env/headers
description: Inline Python scan of ~/.hermes/config.yaml and all profiles/*/config.yaml for non-${ENV} secret literals
resource: agentmemory://observation/obs_mtbf9yib_4238050c2bd0
tags: ["secret scanning", "hardcoded credentials", "MCP server config", "YAML configuration", "env var interpolation ${VAR}", "credential rotation", "硬编码密钥扫描", "commandrun"]
timestamp: 2026-08-27T11:11:24.655370+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 6
confidence: 1
---
# Summary

A security audit script enumerated plaintext credentials stored directly in Hermes YAML configs instead of ${ENV} references, revealing 10 shared MCP secrets duplicated across the GLOBAL config and the ai, cc, develop, and ollama profiles, plus GLOBAL-only cloudflare Authorization header, kilocode provider api_key, and weak web.password. Because credentials are copy-pasted per profile rather than referenced from environment variables, rotating any one of them requires editing up to five files. This confirms a need for secret externalization/migration to env vars or a vault and key rotation.

## Facts
- Scanned files: ~/.hermes/config.yaml (GLOBAL) plus profiles ai, cc, default, develop, ollama (output truncated after ollama).
- Inheritance pattern: profiles mostly duplicate the GLOBAL MCP block verbatim; profile "default" only contains mcp:agentmemory.env.AGENTMEMORY_SECRET.
- Hardcoded literal secret keys found in GLOBAL, ai, cc, develop, ollama: agentmemory.env.AGENTMEMORY_SECRET (len 64), brave-search.env.BRAVE_API_KEY (len 31), atlassian.env.CONFLUENCE_API_TOKEN (len 192), atlassian.env.JIRA_API_TOKEN (len 192, same value as Confluence token), redmine.env.REDMINE_API_KEY (len 40), docmost.env.DOCMOST_API_KEY-ish key (len 24), zen.env.GEMINI_API_KEY (len 39), zen.env.OPENAI_API_KEY (len 51), zen.env.XAI_API_KEY (len 84), zen.env.OPENROUTER_API_KEY (len 73).
- GLOBAL-only findings: cloudflare.headers.Authorization (Bearer token, len 60), providers.kilocode.api_key (JWT-shaped, len 311), web.password (len 7, weak/short).
- develop profile also has web.password set as a literal; ai/cc do not.
- Detection logic: yaml.safe_load; flags values that are non-empty, do not start with "${", and whose key matches regex (?i)(api[_-]?key|api[_-]?token|secret|password|token|authorization|bearer|access[_-]?token|client[_-]?secret); excluded value "not-needed".
- No parse errors reported for the scanned files.
- Secret values were printed partially masked (first 18 + last 6 chars) by the script; full values must not be propagated.

## Concepts
- secret scanning
- hardcoded credentials
- MCP server config
- YAML configuration
- env var interpolation ${VAR}
- credential rotation
- 硬编码密钥扫描

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/ai/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/develop/config.yaml`
- `~/.hermes/profiles/ollama/config.yaml`

_Importance: 6 · Confidence: 1_
