---
type: file_write
title: Wrote script to de-literalize Hermes config secrets into ${ENV} refs
description: /private/tmp/xf_secrets.py — one-shot migration over global + profile config.yaml files
resource: agentmemory://observation/obs_mtbfc2lx_8b301d6552fb
tags: ["secret externalization to environment variables", "ruamel.yaml comment-preserving round-trip", "Hermes MCP server configuration", "config migration script", "parse but do not print secret values", "profile config synchronization", "file_write"]
timestamp: 2026-08-27T11:13:03.237532+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 6
confidence: 1
---
# Summary

A migration script was created to remove hardcoded secrets from all Hermes config files by replacing them with ${ENV} references and to propagate global MCP server definitions into every profile. It preserves YAML comments/ordering via ruamel.yaml, deduplicates skills.external_dirs, and reports per-file changes. This centralizes secrets in .env while keeping profile configs in sync.

## Facts
- Script written to /private/tmp/xf_secrets.py (3790 bytes, lint ok, dirs_created true)
- Uses ruamel.yaml (YAML with preserve_quotes, indent mapping=2/sequence=4/offset=2) to preserve comments and key order
- Targets ~/.hermes/config.yaml as source of truth, plus glob ~/.hermes/profiles/*/config.yaml
- MCP env keys de-literalized to ${KEY} refs: AGENTMEMORY_SECRET, BRAVE_API_KEY, CONFLUENCE_API_TOKEN, JIRA_API_TOKEN, REDMINE_API_KEY, DOCMOST_PASSWORD, GEMINI_API_KEY, OPENAI_API_KEY, XAI_API_KEY, OPENROUTER_API_KEY
- HEADER_MAP: server "cloudflare" header "Authorization" -> ${CLOUDFLARE_MCP_AUTHORIZATION}
- web.password -> ${HERMES_WEB_PASSWORD}
- is_secret_str() only treats non-empty strings not already starting with "${" as literal secrets
- Duplicates any global mcp_servers entry missing from a profile (append-only; profile-only servers preserved)
- Collapses duplicate skills.external_dirs entries after expanduser normalization
- Prints a per-file change report grouped under "=== CHANGES PER FILE ==="

## Concepts
- secret externalization to environment variables
- ruamel.yaml comment-preserving round-trip
- Hermes MCP server configuration
- config migration script
- parse but do not print secret values
- profile config synchronization

## Files
- `/private/tmp/xf_secrets.py`
- `~/.hermes/config.yaml`

_Importance: 6 · Confidence: 1_
