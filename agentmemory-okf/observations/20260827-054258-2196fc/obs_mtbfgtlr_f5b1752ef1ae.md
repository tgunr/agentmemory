---
type: file_edit
title: Secret hygiene documentation expanded with .env externalization rules
description: SKILL.md patch in ~/.hermes cross-profile-skills directory
resource: agentmemory://observation/obs_mtbfgtlr_f5b1752ef1ae
tags: ["Secret hygiene", ".env externalization", "Environment variable expansion", "ruamel.yaml preserve_quotes", "Git-ignored secrets", "file_edit"]
timestamp: 2026-08-27T11:16:44.874057+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 7
confidence: 1
---
# Summary

A patch updated SKILL.md to replace a brief secret hygiene warning with detailed instructions for externalizing secrets to .env files instead of duplicating inline literals across config.yaml and profile configs. The change emphasizes that ~/.hermes is a git repo with tracked config files, so secrets must live in the git-ignored .env and be referenced via ${VAR} expansion. It also specifies verification steps, ruamel.yaml usage, and loader gotchas around global config being read once per process.

## Facts
- Path: /Users/davec/.hermes/skills/autonomous-ai-agents/cross-profile-skills/SKILL.md
- Replaced brief secret hygiene section with detailed .env externalization pattern
- ~/.hermes is a git repo; config.yaml is tracked, so inline secrets would be committed
- ~/.hermes/.env (mode 0600) is git-ignored via *.env in .gitignore and auto-loaded by gateway
- Loader hermes_cli/config.py:_expand_env_vars recursively expands ${VAR} and ${env:VAR} in all string values including nested mcp_servers.*.env and headers
- Replace inline secret literals with ${KEY} matching existing .env keys (e.g., AGENTMEMORY_SECRET, BRAVE_API_KEY, JIRA_API_TOKEN, etc.)
- Do NOT externalize provider api_key for local-only providers (apple-fm, llamacpp, turboquant, ollama-launch) as they have no .env key
- Use ruamel.yaml with preserve_quotes=True, not yaml.safe_dump, to avoid stripping comments/reordering
- Verify with: git diff -- config.yaml profiles/*/config.yaml | grep '^+' | grep -E '<literal-secret>' must return nothing
- Back up every file first: cp config.yaml config.yaml.bak-copy-<ts>

## Concepts
- Secret hygiene
- .env externalization
- Environment variable expansion
- ruamel.yaml preserve_quotes
- Git-ignored secrets

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/cross-profile-skills/SKILL.md`

_Importance: 7 · Confidence: 1_
