---
type: Search
title: Search for quick and slash command references
description: Content search in the Hermes agent repository for quick commands, slash commands, and $1/$2 placeholders.
resource: agentmemory://observation/obs_mt9ym8xc_103b1abc4408
tags: ["slash commands", "quick commands", "CLI command handling", "TUI gateway", "argument placeholders", "Hermes agent", "search"]
timestamp: 2026-08-26T10:37:18.382317+00:00
source: agentmemory
session_id: 20260826_053455_b533ce
importance: 2
confidence: 1
---
# Summary

A content search of the Hermes agent repository found 20 files mentioning quick commands, slash commands, or $1/$2 placeholders. The results span CLI, TUI gateway, agent runner, docs, locales, Nix, and skill scripts, but only filenames were returned, so no implementation details or matched lines are known from this observation.

## Facts
- Tool search_files ran in /Users/davec/.hermes/hermes-agent with limit 20 and output_mode files_only.
- Pattern was quick_commands|slash command|$1|$2 and target was content.
- total_count was 20, and the response returned 20 file paths only with no matched line snippets or line numbers.
- Results include CLI, TUI gateway, agent runner, state search, locale, documentation, Nix, and skill/script files.
- Key implementation-adjacent files include cli.py, tui_gateway/slash_worker.py, run_agent.py, and hermes_state_search.py.

## Concepts
- slash commands
- quick commands
- CLI command handling
- TUI gateway
- argument placeholders
- Hermes agent

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_state_search.py`
- `/Users/davec/.hermes/hermes-agent/cron/blueprint_catalog.py`
- `/Users/davec/.hermes/hermes-agent/locales/ar.yaml`
- `/Users/davec/.hermes/hermes-agent/cli.py`
- `/Users/davec/.hermes/hermes-agent/hermes_logging.py`
- `/Users/davec/.hermes/hermes-agent/locales/en.yaml`
- `/Users/davec/.hermes/hermes-agent/AGENTS.md`
- `/Users/davec/.hermes/hermes-agent/nix/lib.nix`
- `/Users/davec/.hermes/hermes-agent/nix/checks.nix`
- `/Users/davec/.hermes/hermes-agent/optional-skills/productivity/here-now/scripts/drive.sh`
- `/Users/davec/.hermes/hermes-agent/optional-skills/productivity/here-now/scripts/publish.sh`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/slash_worker.py`
- `/Users/davec/.hermes/hermes-agent/run_agent.py`
- `/Users/davec/.hermes/hermes-agent/scripts/ci/test_install_ps1_path_migration.ps1`
- `/Users/davec/.hermes/hermes-agent/optional-skills/productivity/shopify/SKILL.md`
- `/Users/davec/.hermes/hermes-agent/nix/moduleCommon.nix`
- `/Users/davec/.hermes/hermes-agent/optional-skills/productivity/shop/SKILL.md`
- `/Users/davec/.hermes/hermes-agent/docs/billing-lifecycle.md`
- `/Users/davec/.hermes/hermes-agent/optional-skills/productivity/shop/references/catalog-mcp.md`

_Importance: 2 · Confidence: 1_
