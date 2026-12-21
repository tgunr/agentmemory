---
type: FileRead
title: Read apply_classify.py MCP enabled-toggle script
description: Utility for applying /classify suggestions by toggling MCP server enabled flags in config.yaml
resource: agentmemory://observation/obs_mtf39luz_13596aae95e5
tags: ["Python CLI script", "YAML configuration editing", "MCP server enablement", "dry-run and idempotency", "profile-aware config path resolution", "line-preserving text editing", "fileread"]
timestamp: 2026-08-30T00:46:17.574210+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 4
confidence: 1
---
# Summary

The read revealed a guarded Python utility for safely applying /classify suggestions by toggling only MCP server enabled flags in the active profile config.yaml. Its design emphasizes dry-run defaults, idempotency, explicit user approval, and line-preserving edits so comments and unrelated config content are not destroyed.

## Facts
- Script applies a /classify suggestion by flipping the enabled flags of mcp_servers in config.yaml; only the enabled key is changed, while command, args, env, secrets, and all other keys are preserved.
- It is dry-run by default and requires --apply to write config.yaml; re-running with the same set is idempotent and produces no changes when already matching.
- The script is meant to run only after the user explicitly accepts a /classify suggestion; it is never invoked automatically.
- It resolves the active profile config via HERMES_HOME, defaulting to ~/.hermes, and reads config.yaml under that path to honor profile-specific homes.
- It loads YAML with yaml.safe_load, validates that mcp_servers is a mapping, and errors if requested servers are missing or the structure is invalid.
- It computes flips only when an existing server enabled value differs, prints planned changes, and writes only enabled lines inside the mcp_servers block to preserve comments and the rest of the file structure.
- Usage examples include python3 apply_classify.py --enable redmine --dry-run, python3 apply_classify.py --enable apple-mcp iMCP --apply, and --enable with no names to disable all servers.

## Concepts
- Python CLI script
- YAML configuration editing
- MCP server enablement
- dry-run and idempotency
- profile-aware config path resolution
- line-preserving text editing

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 4 · Confidence: 1_
