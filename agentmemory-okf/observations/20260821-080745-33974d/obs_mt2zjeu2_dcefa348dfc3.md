---
type: discovery
title: Commands catalog grep across Hermes agent codebase
description: Searched ~/.hermes/hermes-agent for commands.catalog RPC and catalog builder implementations
resource: agentmemory://observation/obs_mt2zjeu2_dcefa348dfc3
tags: ["commands.catalog RPC", "CommandsCatalogResponse type", "tool catalog builder (build_catalog)", "model catalog get_catalog with mtime cache", "MCP catalog entry validation", "discovery"]
timestamp: 2026-08-21T13:28:42.455643+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 3
confidence: 1
---
# Summary

A grep was run to trace how the commands.catalog catalog flows between the gateway and the TUI. It found the frontend RPC call sites and the CommandsCatalogResponse type, plus several unrelated catalog builders (tools, models, MCP entries) in the backend, giving a map of catalog infrastructure for further tracing. This helps determine where the actual gateway handler for the 'commands.catalog' RPC is implemented.

## Facts
- Frontend ui-tui calls RPC 'commands.catalog' with an empty object in createGatewayEventHandler.ts:669, typed as CommandsCatalogResponse.
- ui-tui/src/slash/commands/ops.ts:470 also invokes rpc<CommandsCatalogResponse>('commands.catalog', {}) inside ctx.guarded.
- gatewayTypes.ts:30 defines the CommandsCatalogResponse interface used by the UI.
- core.ts:103 references ctx.local.catalog.skillCount, showing the catalog payload includes a skill command count.
- Backend tool catalog builders live in tools/tool_search.py: build_catalog, build_catalog_listing, and build_catalog_listing_with_form.
- hermes_cli/web_server.py defines _build_catalog_entry (line 9023) and builds catalog entries around lines 8916-8923; mcp_catalog.py:844 rejects entries with "suspicious command/args configuration".
- hermes_cli/model_catalog.py provides get_catalog() (line 268) with mtime-based caching, and website/scripts/generate-skill-docs.py has build_catalog_md_bundled/build_catalog_md_optional for markdown docs.

## Concepts
- commands.catalog RPC
- CommandsCatalogResponse type
- tool catalog builder (build_catalog)
- model catalog get_catalog with mtime cache
- MCP catalog entry validation

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/createGatewayEventHandler.ts`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/slash/commands/ops.ts`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/slash/commands/core.ts`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/gatewayTypes.ts`
- `/Users/davec/.hermes/hermes-agent/tools/tool_search.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_server.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/mcp_catalog.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/model_catalog.py`

_Importance: 3 · Confidence: 1_
