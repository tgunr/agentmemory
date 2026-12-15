---
type: file_edit
title: Update agentmemory-hermes-integration memory
description: Patching troubleshooting notes for Ollama and launchd issues
resource: agentmemory://observation/obs_muyge0jj_2ab8d15c7138
tags: ["Ollama troubleshooting", "launchd TCC permission errors", "SMB symlink write permissions", "circuit breaker pattern", "file_edit"]
timestamp: 2026-10-07T18:40:57.914882+00:00
source: agentmemory
session_id: 0f34d0593386
importance: 5
confidence: 1
---
# Summary

The memory was updated to include specific troubleshooting steps for Ollama connectivity and a critical fix for a launchd crash loop caused by permission issues on SMB-mounted log directories.

## Facts
- Ollama 404 errors occur when models (llama3.2:3b, qwen3-embedding) are missing despite the service being up.
- Circuit breaker triggers after repeated failures, requiring a success to reset.
- com.davec.ollama-lan crash loop caused by TCC denying writes to SMB-mounted symlinks in ~/.ollama/logs via launchd.
- Fix involved redirecting logs to a local directory ~/.ollama/logs-local/ to avoid permission errors.

## Concepts
- Ollama troubleshooting
- launchd TCC permission errors
- SMB symlink write permissions
- circuit breaker pattern

_Importance: 5 · Confidence: 1_
