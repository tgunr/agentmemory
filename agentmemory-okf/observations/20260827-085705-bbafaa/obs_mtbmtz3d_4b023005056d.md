---
type: FileRead
title: Hermes config shows Ollama exec commands and security settings
description: Reading /Users/davec/.hermes/config.yaml lines 663-692
resource: agentmemory://observation/obs_mtbmtz3d_4b023005056d
tags: ["Hermes configuration", "Ollama API integration", "exec hooks", "security settings", "fileread"]
timestamp: 2026-08-27T14:42:55.847539+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 3
confidence: 1
---
# Summary

Read a section of the Hermes configuration file revealing Ollama model execution commands and security settings. The config defines several exec hooks for sending prompts to local Ollama instances and managing model sessions, with security features like secret redaction and Tirith enabled but website blocking disabled.

## Facts
- File path: /Users/davec/.hermes/config.yaml
- Total lines: 1126; file size: 26361 bytes; content shown is truncated
- Exec commands target Ollama API at http://127.0.0.1:11434/api/generate for models qwen3:latest-128k and qwen3.6:27b-mlx
- Named commands include tq27 (qwen3.6:27b-mlx), reset (hermes session reset), tq-stop, mini-suspend, mini-restore
- Security settings: hooks_auto_accept false, redact_secrets true, tirith_enabled true, tirith_timeout 5, tirith_fail_open true, website_blocklist disabled

## Concepts
- Hermes configuration
- Ollama API integration
- exec hooks
- security settings

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
