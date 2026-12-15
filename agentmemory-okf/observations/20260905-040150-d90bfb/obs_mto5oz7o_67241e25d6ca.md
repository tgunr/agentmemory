---
type: FileRead
title: Read tool registry implementation
description: Exploring the central tool registration mechanism
resource: agentmemory://observation/obs_mto5oz7o_67241e25d6ca
tags: ["tool registry pattern", "AST parsing", "error truncation", "cycle-safe imports", "module-level registration", "fileread"]
timestamp: 2026-09-05T09:04:09.537421+00:00
source: agentmemory
session_id: 20260905_040150_d90bfb
importance: 6
confidence: 1
---
# Summary

I examined the core tool registry implementation to understand how tools are discovered and registered. This revealed the mechanism for preventing context overflow via error truncation and the AST-based discovery method used to scan tool modules.

## Facts
- The registry uses a decorator-like pattern where tools call `registry.register()` at import time.
- It implements error truncation logic (`_bound_error_text`, `_bound_json_error_result`) to prevent oversized error messages from bloating model context.
- Discovery uses AST parsing (`ast` module) to identify registration calls in tool files without executing them prematurely.
- The architecture is designed to be cycle-safe: `registry.py` imports nothing from the tools or `model_tools`.

## Concepts
- tool registry pattern
- AST parsing
- error truncation
- cycle-safe imports
- module-level registration

## Files
- `/Users/davec/.hermes/hermes-agent/tools/registry.py`

_Importance: 6 · Confidence: 1_
