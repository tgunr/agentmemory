---
type: CommandRun
title: Queried projects DB and checked Products path
description: Terminal command returned exit 1 because /Volumes/projects/Products does not exist
resource: agentmemory://observation/obs_mxhnsbv6_ec4af88201b3
tags: ["SQLite query", "project registry lookup", "path verification", "macOS /Volumes directory", "commandrun"]
timestamp: 2026-12-10T14:35:05.106632+00:00
source: agentmemory
session_id: local-7af50b71b6623d971cb714eb1cc57c54420ebebda86847b6a0015f7111565eeb
importance: 2
confidence: 1
---
# Summary

A terminal command was run to look up a project named or slugs "products" in the local projects database and verify an expected macOS path. The lookup completed with a nonzero exit because the checked path was missing, so this diagnostic step did not confirm the project location.

## Facts
- Ran sqlite3 against ~/.hermes/projects.db to find a project with slug 'products' or lowercase name 'products', selecting id, slug, name, primary_path, parent_id, and archived.
- Also checked /Volumes/projects/Products with ls -ld.
- The path /Volumes/projects/Products does not exist and ls reported "No such file or directory".
- Combined command exited with code 1; no project row output was present in the tool output.

## Concepts
- SQLite query
- project registry lookup
- path verification
- macOS /Volumes directory

## Files
- `~/.hermes/projects.db`

_Importance: 2 · Confidence: 1_
