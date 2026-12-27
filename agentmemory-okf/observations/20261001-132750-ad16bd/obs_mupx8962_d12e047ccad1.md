---
type: FileRead
title: Read projects_db.py connect/connect_closing functions
description: Lines 110-149 of hermes_cli/projects_db.py
resource: agentmemory://observation/obs_mupx8962_d12e047ccad1
tags: ["SQLite connection management", "schema migration", "context manager", "fileread"]
timestamp: 2026-10-01T19:22:27.046849+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 3
confidence: 1
---
# Summary

Inspected the database connection layer of projects_db.py, covering the connect() initializer (schema + additive migrations) and the connect_closing() context manager used to prevent connection leaks. Reading stopped partway through the ProjectFolder dataclass definition.

## Facts
- connect() opens the per-profile projects DB via open_db with WAL/DELETE fallback and idempotent schema init cached per resolved path in _INITIALIZED_PATHS
- _initialize runs SCHEMA_SQL, then adds any missing optional project columns listed in _OPTIONAL_PROJECT_COLUMNS using _add_column_if_missing
- connect_closing() is a context manager wrapping connect() that closes the connection on exit to avoid fd leaks in long-lived gateway/dashboard processes
- ProjectFolder dataclass definition begins at line 148
- File is 485 lines total; read was truncated at line 149 with hint to continue at offset 150

## Concepts
- SQLite connection management
- schema migration
- context manager

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py`

_Importance: 3 · Confidence: 1_
