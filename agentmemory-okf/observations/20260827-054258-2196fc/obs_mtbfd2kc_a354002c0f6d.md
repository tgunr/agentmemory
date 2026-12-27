---
type: CommandRun
title: Hermes config secret audit found 18 inline secrets
description: Ran Python audit script against ~/.hermes config files
resource: agentmemory://observation/obs_mtbfd2kc_a354002c0f6d
tags: ["secret externalization", "environment variable substitution", "YAML config audit", "Hermes configuration", "commandrun"]
timestamp: 2026-08-27T11:13:49.854210+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 5
confidence: 1
---
# Summary

A Python script audited Hermes YAML configuration files for hardcoded secrets, YAML validity, and environment variable reference resolution. It found 18 inline secret literals across the global config and multiple profiles that still need externalization to .env, while confirming all YAML is valid and all existing ${} references resolve correctly.

## Facts
- Audited ~/.hermes/config.yaml and all ~/.hermes/profiles/*/config.yaml files
- Found 18 remaining inline secret literals not using ${} references
- Inline secrets include: GLOBAL providers.kilocode.api_key (len 311); cloudflare.headers.Authorization in ai, cc, develop, ollama, personal, ranch, shop, systems profiles (len 60 each)
- Other inline secrets: default profile brave-search BRAVE_API_KEY (31), atlassian CONFLUENCE_API_TOKEN/JIRA_API_TOKEN (192 each), redmine REDMINE_API_KEY (40), docmost DOCMOST_PASSWORD (24), zen GEMINI_API_KEY (39), zen OPENAI_API_KEY (51), zen XAI_API_KEY (84), zen OPENROUTER_API_KEY (73)
- All YAML files parse successfully (OK for GLOBAL, ai, cc, default, develop, ollama, personal, ranch, shop, systems)
- All ${} references resolve from ~/.hermes/.env; no unresolved or empty env vars

## Concepts
- secret externalization
- environment variable substitution
- YAML config audit
- Hermes configuration

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/*/config.yaml`
- `~/.hermes/.env`

_Importance: 5 · Confidence: 1_
