---
type: Search
title: Search for vault references in Python files
description: Recursive grep in /Users/davec/.hermes/hermes-agent for "vault" within *.py
resource: agentmemory://observation/obs_mxf1uvo3_4b82b3543bc9
tags: ["vault", "Python", "grep recursive search", "Hermes agent repository", "browser vault tooling", "evaluation end-to-end tasks", "search"]
timestamp: 2026-12-08T18:45:40.179875+00:00
source: agentmemory
session_id: local-928fbe6075ffb2e97fbcb7ceebe21f6140aaec2278e549395ac84fa8a7a481ea
importance: 2
confidence: 1
---
# Summary

A recursive search was run to locate Python files mentioning vault in the Hermes agent repository. The results indicate vault-related functionality spans evaluation tasks, browser automation, environment tooling, and session/delegation code, useful for narrowing later inspection.

## Facts
- Command: cd /Users/davec/.hermes/hermes-agent && grep -rn --include=*.py -l "vault" . | head -20
- Command completed with exit code 0 and no error.
- Search returned 20 file paths because of head -20; grep was limited to Python files and used -l, so matching line content was not returned.
- Results include evaluation files for session search, vault fill live end-to-end, prefix rediet, and schema deduplication, plus browser vault and browser session tools, environment tooling, thread/delegation code, code kernel, drive preview, MCP tool sampling, and terminal tool guards.

## Concepts
- vault
- Python
- grep recursive search
- Hermes agent repository
- browser vault tooling
- evaluation end-to-end tasks

## Files
- `/Users/davec/.hermes/hermes-agent/evals/session_search_schema/tasks.py`
- `/Users/davec/.hermes/hermes-agent/evals/vault_fill_live_e2e.py`
- `/Users/davec/.hermes/hermes-agent/evals/prefix_rediet/worker.py`
- `/Users/davec/.hermes/hermes-agent/evals/prefix_rediet/run.py`
- `/Users/davec/.hermes/hermes-agent/evals/schema_dedupe/worker.py`
- `/Users/davec/.hermes/hermes-agent/tools/browser_vault_context.py`
- `/Users/davec/.hermes/hermes-agent/tools/approval_hermes_store.py`
- `/Users/davec/.hermes/hermes-agent/tools/browser_use_cli.py`
- `/Users/davec/.hermes/hermes-agent/tools/browser_harness_dirs.py`
- `/Users/davec/.hermes/hermes-agent/tools/browser_real_profile_logins.py`
- `/Users/davec/.hermes/hermes-agent/tools/environments/local.py`
- `/Users/davec/.hermes/hermes-agent/tools/thread_context.py`
- `/Users/davec/.hermes/hermes-agent/tools/delegation_redaction.py`
- `/Users/davec/.hermes/hermes-agent/tools/code_kernel.py`
- `/Users/davec/.hermes/hermes-agent/tools/browser_session.py`
- `/Users/davec/.hermes/hermes-agent/tools/drive_preview_tool.py`
- `/Users/davec/.hermes/hermes-agent/tools/mcp_tool_sampling.py`
- `/Users/davec/.hermes/hermes-agent/tools/browser_vault_preview.py`
- `/Users/davec/.hermes/hermes-agent/tools/terminal_tool_guards.py`
- `/Users/davec/.hermes/hermes-agent/tools/browser_vault_tool.py`

_Importance: 2 · Confidence: 1_
