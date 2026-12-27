---
type: CommandRun
title: Searched dist directory for strings and listed contents
description: Ran grep for "10000" and "upstream timeout" in dist/, then listed top-level files
resource: agentmemory://observation/obs_mrtp45yb_ef2f8b29b418
tags: ["dist build directory", "grep search", "sourcemap files", "file reconnaissance", "commandrun"]
timestamp: 2026-07-20T20:47:17.021909+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to search the dist build directory for occurrences of "10000" and "upstream timeout", then list top-level contents and verify dist/index.mjs exists. The searches identified relevant sourcemaps and source files containing the target strings, suggesting investigation into build output or runtime behavior.

## Facts
- "10000" found in dist/src-6GNGYl7D.mjs.map, dist/index.mjs.map, dist/viewer/index.html, dist/cli.mjs.map
- "upstream timeout" found in dist/src-6GNGYl7D.mjs.map, dist/index.mjs.map, dist/index.mjs, dist/src-6GNGYl7D.mjs
- dist/index.mjs exists, 719943 bytes, permissions -rwxr-xr-x, owner davec wheel
- dist top-level includes cli.mjs, index.mjs, standalone.mjs, viewer/, hooks/, docker-compose.yml, iii-config.yaml

## Concepts
- dist build directory
- grep search
- sourcemap files
- file reconnaissance

## Files
- `dist/index.mjs`
- `dist/src-6GNGYl7D.mjs`
- `dist/viewer/index.html`
- `dist/cli.mjs.map`

_Importance: 3 · Confidence: 1_
