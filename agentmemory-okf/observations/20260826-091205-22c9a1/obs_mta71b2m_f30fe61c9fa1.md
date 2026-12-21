---
type: FileRead
title: Read Hermes default config provider section
description: lines 99-143 of /Users/davec/.hermes/profiles/default/config.yaml
resource: agentmemory://observation/obs_mta71b2m_f30fe61c9fa1
tags: ["AI provider configuration", "LLM model endpoints", "config.yaml", "fileread"]
timestamp: 2026-08-26T14:32:57.930687+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 3
confidence: 1
---
# Summary

Read the middle portion of the Hermes default profile config, revealing two LLM providers (llamacpp local API and turboquant local MLX models) along with commented security settings and the start of a fallback model section. The file is larger than the read window, requiring offset=144 to continue.

## Facts
- Config file has 163 total lines, 5800 bytes, read was truncated at line 143
- Provider llamacpp configured at http://127.0.0.1:8081/v1 with model llama3.2:3b, context_length 65536
- Provider turboquant configured at http://127.0.0.1:8000/v1 with three local models under /Users/davec/MCP_Local/, context_lengths 131072 and 262144
- _config_version is 39; agent section is empty
- Security section (redact_secrets, tirith) is commented out with default redaction ON
- Fallback Model section begins at line 143

## Concepts
- AI provider configuration
- LLM model endpoints
- config.yaml

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 3 · Confidence: 1_
