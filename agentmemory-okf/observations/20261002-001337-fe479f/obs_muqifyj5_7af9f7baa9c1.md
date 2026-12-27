---
type: CommandRun
title: Inspected FastAPI routes, CLI args, and git state in imgtagplus-fork
description: Workdir: /Users/davec/Desktop/DXF/imgtagplus-fork
resource: agentmemory://observation/obs_muqifyj5_7af9f7baa9c1
tags: ["FastAPI routes", "CLI argument parsing", "git fork remote configuration", "commandrun"]
timestamp: 2026-10-02T05:16:18.445619+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 4
confidence: 1
---
# Summary

Ran a diagnostic command to enumerate FastAPI route decorators in server.py, CLI argument definitions and main entrypoint in cli.py, and git repository state. The fork tracks both a personal origin and the upstream flatdotcodes repo, with recent work focused on tag CRUD and persistence fixes. Working tree is clean.

## Facts
- FastAPI routes in imgtagplus/server.py include middleware at line 179 and endpoints: / (206), /api/browse (230), /api/images (264), /api/image (302), /api/taxonomy (400), /api/tags (409), /api/tags/user (435), /api/tags/override (456), /api/tags/delete (483), /api/tags/reset-deletion (510), /api/models (531), /api/system (537), /api/status (543), /api/stop (549), /health (563), /api/tag (568), /api/stream (696), /api/logs/download (758)
- CLI in imgtagplus/cli.py defines arguments starting at line 234, including --start-server, --stop-server, --restart-server; main() function at line 346
- Latest commit: 44d8d12 fix(tags): repair tag CRUD + feedback persistence and add its test suite; prior: d2bf600 wip: checkpoint tag-CRUD/persistence work
- Git remotes: origin git@github.com:tgunr/imgtagplus.git, upstream https://github.com/flatdotcodes/imgtagplus.git
- git status --short returned no output, indicating a clean working tree

## Concepts
- FastAPI routes
- CLI argument parsing
- git fork remote configuration

## Files
- `imgtagplus/server.py`
- `imgtagplus/cli.py`

_Importance: 4 · Confidence: 1_
