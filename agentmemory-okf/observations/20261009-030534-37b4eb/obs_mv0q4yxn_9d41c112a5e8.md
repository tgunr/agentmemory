---
type: Search
title: Search for "fast-jev" / "context engine" in skills returned 0 visible matches
description: Regex search over /Users/davec/.hermes/skills with limit 20
resource: agentmemory://observation/obs_mv0q4yxn_9d41c112a5e8
tags: ["file search filtering", "hidden/gitignored file exclusion", "search index cache", "skills catalog lookup", "search"]
timestamp: 2026-10-09T08:49:24.440903+00:00
source: agentmemory
session_id: 20261009_030534_37b4eb
importance: 3
confidence: 1
---
# Summary

A regex search for fast-jev and context-engine variants across the Hermes skills directory returned no matches in visible files. The tool flagged that 15 matches exist inside three .hub/index-cache JSON catalogs (clawhub_search_catalog, clawhub_catalog, hermes-index) that are hidden or gitignored and therefore excluded by default. To find skill definitions, the search likely needs to target those cache files explicitly or disable hidden-file filtering.

## Facts
- Pattern used: fast-jev|context engine|contextEngine|context\.engine
- Path searched: /Users/davec/.hermes/skills
- total_count: 0 matches in visible files
- Warning reported 15 matches in 3 hidden/gitignored files
- Hidden matching files: /Users/davec/.hermes/skills/.hub/index-cache/clawhub_search_catalog_v1_8689cd4461b5977aa047a799c481c438.json
- Hidden matching files: /Users/davec/.hermes/skills/.hub/index-cache/clawhub_catalog_v1.json
- Hidden matching files: /Users/davec/.hermes/skills/.hub/index-cache/hermes-index.json
- Hidden files are excluded from search results by default (gitignore/hidden filtering)
- Search limit was 20

## Concepts
- file search filtering
- hidden/gitignored file exclusion
- search index cache
- skills catalog lookup

## Files
- `/Users/davec/.hermes/skills/.hub/index-cache/clawhub_search_catalog_v1_8689cd4461b5977aa047a799c481c438.json`
- `/Users/davec/.hermes/skills/.hub/index-cache/clawhub_catalog_v1.json`
- `/Users/davec/.hermes/skills/.hub/index-cache/hermes-index.json`

_Importance: 3 · Confidence: 1_
