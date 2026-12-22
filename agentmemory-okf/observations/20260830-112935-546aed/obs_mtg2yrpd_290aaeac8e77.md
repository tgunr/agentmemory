---
type: CommandRun
title: Investigate basic-memory wikilink/relation parsing disable setting
description: Searched DB schema, docs, and CLI help for ignore-wikilinks or disable-links option
resource: agentmemory://observation/obs_mtg2yrpd_290aaeac8e77
tags: ["basic-memory", "wikilinks", "relation parsing", "watch_service", "MCP server lifespan", "commandrun"]
timestamp: 2026-08-30T17:25:38.110413+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 3
confidence: 1
---
# Summary

Ran a terminal investigation to determine whether basic-memory has a configuration option to ignore wikilinks or disable relation parsing. Checked the sqlite project table schema, grepped config/docs for watch/disable-links patterns, and inspected the mcp CLI help. No disable_links or wikilink-ignoring setting was found; only watch_service references and generic MCP sync/lifespan messaging appeared.

## Facts
- basic-memory memory.db project table columns: id, name, description, permalink, path, is_active, is_default, created_at, updated_at, last_scan_timestamp, last_file_count, external_id
- Grep of /Users/davec/.config/basic-memory/ for watch_*/disable_*links/links_to/parse.*wikilink returned only "watch_service" matches, no disable_links setting found
- basic-memory mcp --help output references initialization, file sync, and cleanup handled by MCP server's lifespan; no --no-watch or link-related flag surfaced
- No evidence found of a setting to ignore wikilinks or disable relation parsing

## Concepts
- basic-memory
- wikilinks
- relation parsing
- watch_service
- MCP server lifespan

## Files
- `/Users/davec/.basic-memory/memory.db`
- `/Users/davec/.config/basic-memory/`

_Importance: 3 · Confidence: 1_
