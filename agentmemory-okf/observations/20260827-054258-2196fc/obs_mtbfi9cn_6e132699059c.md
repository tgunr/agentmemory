---
type: file_write
title: Wrote audit_secrets.py secret validation script
description: Hermes cross-profile skills scripts directory
resource: agentmemory://observation/obs_mtbfi9cn_6e132699059c
tags: ["secret audit", "config validation", "environment variable resolution", "Hermes config", "file_write"]
timestamp: 2026-08-27T11:17:51.894064+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 5
confidence: 1
---
# Summary

A new audit_secrets.py Python utility was written to the Hermes autonomous AI agent cross-profile skills scripts directory. The 6740-byte script validates that Hermes configuration files contain no inline secret literals and that every ${KEY} reference resolves from ~/.hermes/.env. It inspects global and per-profile config files across mcp_servers env/headers, web.password, and provider api_key fields, reporting mismatches, missing .env keys, or unmapped secrets.

## Facts
- Wrote /Users/davec/.hermes/skills/autonomous-ai-agents/cross-profile-skills/scripts/audit_secrets.py
- 6740 bytes written; directories created; file verified after write
- Lint status: ok with no output
- Script audits ~/.hermes/config.yaml and profiles/*/config.yaml for inline secret literals
- Checks mcp_servers.*.env/.headers, web.password, and providers.*.api_key for non-${} secret values
- Validates ${KEY} / ${env:KEY} references resolve against ~/.hermes/.env and are non-empty
- Requires PyYAML and python-dotenv; exits 0 when clean, non-zero on problems

## Concepts
- secret audit
- config validation
- environment variable resolution
- Hermes config

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/cross-profile-skills/scripts/audit_secrets.py`

_Importance: 5 · Confidence: 1_
