---
type: file_write
title: Created second-pass secret redaction script
description: Script replaces known secret literals with ${ENV} references across Hermes YAML configs
resource: agentmemory://observation/obs_mtbfe9rk_550ef7d62d76
tags: ["secret redaction", "environment variable substitution", "YAML configuration", "MCP server configuration", "ruamel.yaml", "file_write"]
timestamp: 2026-08-27T11:14:45.863344+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 6
confidence: 1
---
# Summary

Created a standalone Python script to perform a second pass over Hermes configuration files, converting any remaining known secret literals into environment-variable references. This reduces plaintext secrets in configs while keeping values resolvable from .env.

## Facts
- Wrote /private/tmp/xf_secrets_fix.py (2445 bytes), lint ok and verified.
- Script processes ~/.hermes/config.yaml plus sorted profiles/*/config.yaml, targeting all 9 configs.
- Uses ruamel.yaml with preserve_quotes and mapping indent 2, sequence indent 4, offset 2.
- Replaces MCP env values for AGENTMEMORY_SECRET, BRAVE_API_KEY, CONFLUENCE_API_TOKEN, JIRA_API_TOKEN, REDMINE_API_KEY, DOCMOST_PASSWORD, GEMINI_API_KEY, OPENAI_API_KEY, XAI_API_KEY, and OPENROUTER_API_KEY with ${KEY}.
- Replaces MCP headers Authorization with ${CLOUDFLARE_MCP_AUTHORIZATION}, web.password with ${HERMES_WEB_PASSWORD}, and provider api_key with ${KILOCODE_API_KEY} for kilocode or ${PROVIDER}_API_KEY otherwise.
- Only rewrites non-empty strings not already starting with ${, then prints per-file changes and total conversion count.

## Concepts
- secret redaction
- environment variable substitution
- YAML configuration
- MCP server configuration
- ruamel.yaml

## Files
- `/private/tmp/xf_secrets_fix.py`

_Importance: 6 · Confidence: 1_
