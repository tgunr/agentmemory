---
type: CommandRun
title: Hermes CLI env var expansion test exposed partial secrets and config KeyError
description: Python diagnostic script ran in /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_mtbffo0e_6532ca136f69
tags: ["environment variable expansion", "secrets management", "MCP server configuration", "Hermes CLI config", "Python dotenv", "commandrun"]
timestamp: 2026-08-27T11:15:50.963414+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 5
confidence: 1
---
# Summary

A diagnostic Python script was run to verify Hermes CLI config environment variable expansion and confirm no literal secret substrings survive expansion. It resolved several MCP server secrets but crashed with KeyError: 'web' before completing the leak check, and partial secret values were inadvertently emitted to stdout. The pipeline exit code masked the failure, so the run should be treated as failed until re-run without piping.

## Facts
- Executed python3.13 script from pyenv to test _expand_env_vars on /Users/davec/.hermes/profiles/ai/config.yaml after loading /Users/davec/.hermes/.env
- Successfully resolved and printed partial values for atlassian CONFLUENCE_API_TOKEN, brave-search BRAVE_API_KEY, cloudflare Authorization header, and agentmemory AGENTMEMORY_SECRET
- Script crashed with KeyError: 'web' when accessing exp["web"]["password"], so the leak-detection loop never ran
- Partial secret substrings were printed to stdout before the crash
- Reported exit_code 0 belongs to the head pipeline, not the Python command; the underlying command failed

## Concepts
- environment variable expansion
- secrets management
- MCP server configuration
- Hermes CLI config
- Python dotenv

## Files
- `/Users/davec/.hermes/hermes-agent`
- `/Users/davec/.hermes/.env`
- `/Users/davec/.hermes/profiles/ai/config.yaml`

_Importance: 5 · Confidence: 1_
