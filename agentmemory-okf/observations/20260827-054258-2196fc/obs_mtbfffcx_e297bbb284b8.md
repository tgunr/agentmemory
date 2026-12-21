---
type: CommandRun
title: Verified Hermes configs: no inline secrets, all refs resolve, YAML valid
description: Post-migration sanity check of ~/.hermes config and profile configs using a Python audit script
resource: agentmemory://observation/obs_mtbfffcx_e297bbb284b8
tags: ["secret scanning / credential redaction", "environment variable indirection with ${VAR} placeholders", "dotenv / .env configuration", "YAML config validation", "MCP server configuration", "git ignore enforcement for secrets", "commandrun"]
timestamp: 2026-08-27T11:15:39.547758+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 7
confidence: 1
---
# Summary

A Python audit script was run against the Hermes global and per-profile YAML configs to confirm that credentials had been moved out of inline literals into .env references. All five checks passed: no secret literals remain, every placeholder resolves, YAML parses, profile-specific MCP servers survived, and .env is git-ignored. This validates that the secret-redaction migration is complete and safe to commit.

## Facts
- Check A: no remaining inline secret literals — MCP server env/headers, web.password, and providers.*.api_key either use ${...} references or placeholders (not-needed/empty)
- Check B: every ${...} reference in all config files resolves to a non-empty key in ~/.hermes/.env (env: prefix keys stripped before lookup)
- Check C: all config YAML files parse successfully via yaml.safe_load with no errors
- Check D: profile-scoped MCP servers preserved — BetterTouchTool present in develop and personal profiles, linear present in systems profile
- Check E: ~/.hermes/.env is git-ignored (git check-ignore returns 0), so it will not appear in diffs
- Command exited with code 0 and printed "NONE - clean", "ALL RESOLVE", "all parse OK"

## Concepts
- secret scanning / credential redaction
- environment variable indirection with ${VAR} placeholders
- dotenv / .env configuration
- YAML config validation
- MCP server configuration
- git ignore enforcement for secrets

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/.env`
- `~/.hermes/profiles/develop/config.yaml`
- `~/.hermes/profiles/personal/config.yaml`
- `~/.hermes/profiles/systems/config.yaml`

_Importance: 7 · Confidence: 1_
