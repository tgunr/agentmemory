---
type: CommandRun
title: Blocked tarball build command (recursive delete)
description: Attempted to package opportunity-scanner-classifier 0.2.0 but rm -rf triggered safety block
resource: agentmemory://observation/obs_mxw2l87n_f228a2ce7e2a
tags: ["release packaging", "safety approval", "single-query mode", "commandrun"]
timestamp: 2026-12-20T16:38:14.483108+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 4
confidence: 1
---
# Summary

An attempt to build a release tarball for opportunity-scanner-classifier 0.2.0 was blocked by the safety system because it contained a recursive delete (rm -rf) to clean __pycache__ directories. The tarball itself only lists explicit files, so the cleanup step is unnecessary; re-running without the find/rm command should succeed.

## Facts
- Working directory: /home/davec/.hermes/kanban/workspaces/t_2f9f127b
- Command included mkdir -p dist and tar czf dist/opportunity-scanner-classifier-0.2.0.tar.gz with README.md, pyproject.toml, config.example.yaml, docs, opportunity_scanner package, tests, and fixtures/sample_input.jsonl
- Blocked because find ... -exec rm -rf {} + was flagged as dangerous recursive delete
- Single-query mode (-q) started by a Hermes turn without user present to approve
- Suggested fix: set approvals.single_query_mode: approve in config.yaml, or use an alternative avoiding recursive delete

## Concepts
- release packaging
- safety approval
- single-query mode

## Files
- `/home/davec/.hermes/kanban/workspaces/t_2f9f127b/dist/opportunity-scanner-classifier-0.2.0.tar.gz`

_Importance: 4 · Confidence: 1_
