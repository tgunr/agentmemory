---
type: Search
title: File search for shell/CLI-related code patterns
description: Searched project root with pattern bang_shell|hermes_cli|/shell|shell execution|CLI-only
resource: agentmemory://observation/obs_muflxcq3_ffae20480bcb
tags: ["file search", "CLI-only", "shell execution", "hermes-webui", "search"]
timestamp: 2026-09-24T14:08:20.903092+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 3
confidence: 1
---
# Summary

A file search was executed to locate shell execution and CLI-related code across the project. The query matched 50 files, primarily within the hermes-webui application directory, including API routes, command handlers, tests, static assets, and documentation, along with some system reference files and NLTK data. This helps identify where shell/CLI functionality may be implemented or referenced in the codebase.

## Facts
- Tool: search_files, output_mode: files_only, limit: 50, path: .
- Total results: 50 files matched the search pattern
- Results span hermes-webui/api/, hermes-webui/tests/, hermes-webui/static/, hermes-webui/scripts/, hermes-webui/docs/
- System documentation files found under /usr/share/doc/bash/ and /usr/share/info/
- NLTK data tokenizer files found under ./nltk_data/tokenizers/punkt/ and punkt_tab/
- Notable API files: ./hermes-webui/api/commands.py, ./hermes-webui/api/profiles.py, ./hermes-webui/api/streaming.py
- Notable test files include ./hermes-webui/tests/test_issue4843_pet_webui_command.py and ./hermes-webui/tests/test_agent_source_dependency_audit.py

## Concepts
- file search
- CLI-only
- shell execution
- hermes-webui

## Files
- `./hermes-webui/api/commands.py`
- `./hermes-webui/api/profiles.py`
- `./hermes-webui/api/streaming.py`
- `./hermes-webui/scripts/audit_agent_source_dependencies.py`
- `./hermes-webui/tests/test_issue4843_pet_webui_command.py`
- `./hermes-webui/tests/test_agent_source_dependency_audit.py`

_Importance: 3 · Confidence: 1_
