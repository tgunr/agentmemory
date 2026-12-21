---
type: FileRead
title: Read Kilo config experimental and indexing settings
description: Lines 895-921 of /Users/davec/.config/kilo/kilo.jsonc
resource: agentmemory://observation/obs_mudyzefm_5dfd1b622edf
tags: ["Kilo configuration", "JSONC", "experimental features", "semantic indexing", "LanceDB", "embedding model", "watcher ignore patterns", "disabled providers", "fileread"]
timestamp: 2026-09-23T10:38:19.087615+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 2
confidence: 1
---
# Summary

A read of the Kilo client configuration returned its final lines, covering experimental features and indexing settings. These settings show experimental semantic indexing and telemetry are enabled while persistent indexing is disabled and LanceDB is configured with a Qwen embedding model. The configuration also collapses terminal output, ignores node_modules in the watcher, and disables the lmstudio and 302ai providers.

## Facts
- Read the tail of /Users/davec/.config/kilo/kilo.jsonc from line 895 through line 921; the file has 921 total lines, 25,961 bytes, and was not truncated.
- experimental.codebase_search, experimental.semantic_indexing, experimental.agent_manager_tool, and experimental.openTelemetry are all true.
- indexing.enabled is false; indexing.provider is kilo; indexing.model is qwen/qwen3-embedding-4b; indexing.vectorStore is lancedb; a custom LanceDB directory is optional and currently commented out.
- terminal_command_display is collapsed.
- watcher.ignore contains **/node_modules/**.
- disabled_providers contains lmstudio and 302ai.

## Concepts
- Kilo configuration
- JSONC
- experimental features
- semantic indexing
- LanceDB
- embedding model
- watcher ignore patterns
- disabled providers

## Files
- `/Users/davec/.config/kilo/kilo.jsonc`

_Importance: 2 · Confidence: 1_
