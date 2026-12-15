---
type: FileRead
title: Read Hermes profile configuration
description: Partial read of config.yaml via offset
resource: agentmemory://observation/obs_mxnqb6mv_15348e7386cb
tags: ["YAML configuration", "fallback providers", "message preview settings", "fileread"]
timestamp: 2026-12-14T20:32:21.079149+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 3
confidence: 1
---
# Summary

The user read a chunk of the Hermes free profile configuration file. The snippet reveals message preview settings, fallback provider configurations, and file reading limits.

## Facts
- File path: /Users/davec/.hermes/profiles/free/config.yaml
- Read lines 290 to 304 of 1290 total lines
- Config contains user_message_preview settings (first_lines: 2, last_lines: 2)
- fallback_providers include subq, ollama-launch, and kilocode
- file_read_max_chars is set to 100000

## Concepts
- YAML configuration
- fallback providers
- message preview settings

## Files
- `/Users/davec/.hermes/profiles/free/config.yaml`

_Importance: 3 · Confidence: 1_
