---
type: CommandRun
title: Grep for docmost references and default profile MCP config
description: Hermes post_tool_call hook, command exit code 0
resource: agentmemory://observation/obs_mxz2vtq1_1eec762658e6
tags: ["docmost MCP configuration", "Hermes skills grep search", "profiles/default/config.yaml", "commandrun"]
timestamp: 2026-12-22T19:09:47.449016+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A terminal command searched the Hermes skills and scripts directories for "docmost" references and inspected the default profile config. It discovered docmost is configured as an enabled MCP server in profiles/default/config.yaml with connection details to pve.local:4000, and is referenced across multiple skill files and migration scripts.

## Facts
- Command searched skills/, shared-skills/, cron/jobs.json, scripts/*.sh, scripts/*.py for "docmost", excluding .archive, .curator_backups, .hub
- Found 14 matches including skill references, .curator_ledger.jsonl, .usage.json, classify scripts, and scripts/migrate_mcp.py
- profiles/default/config.yaml line 238 defines docmost MCP: command /usr/bin/node, args /opt/mcp/docmost-mcp/build/index.js, enabled true
- docmost env: DOCMOST_API_URL=http://pve.local:4000, DOCMOST_EMAIL=davec@mac.com, DOCMOST_PASSWORD=${DOCMOST_PASSWORD}
- Task duration 2042 ms, status ok, no error

## Concepts
- docmost MCP configuration
- Hermes skills grep search
- profiles/default/config.yaml

## Files
- `profiles/default/config.yaml`
- `skills/devops/reverse-proxy-debug/references/pve-apache-vhosts.md`
- `skills/self-hosted-services/SKILL.md`
- `scripts/migrate_mcp.py`
- `skills/.curator_ledger.jsonl`

_Importance: 5 · Confidence: 1_
