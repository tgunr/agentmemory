---
type: file_edit
title: Skill manage updates local-model-providers and creates Zed provider doc
description: skill_manage tool applied patch and write_file operations
resource: agentmemory://observation/obs_mwa6yl4n_dff89c286d65
tags: ["skill management", "Ollama server troubleshooting", "Zed AI providers", "OpenAI-compatible provider configuration", "file_edit"]
timestamp: 2026-11-10T04:29:58.001984+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 5
confidence: 1
---
# Summary

The skill_manage tool patched the local-model-providers skill with expanded Ollama server troubleshooting guidance and wrote a new references/zed-ai-providers.md file documenting OpenAI-compatible provider configuration for Zed. Two advisory lint warnings were emitted: a dangling reference that the write_file resolved, and a description length exceeding the skill index display limit.

## Facts
- skill_manage invoked with 2 operations on skill "local-model-providers", both succeeded
- Patch added Ollama troubleshooting: second instance probe on spare port, /api-tagsserialization behind in-flight generations, syscall sampling leaf nodes, SMB startup blob sweep delay, Zed provider wiring reference
- write_file created references/zed-ai-providers.md documenting OpenAI-compatible provider wiring for Zed 1.27 on macOS
- Zed provider API key resolved from env var <PROVIDER_ID>_API_KEY or system keychain, not settings.json api_key field
- Lint warning: dangling-reference to references/zed-ai-providers.md (resolved by the write_file operation)
- Lint warning: description 106 chars exceeds 60 char skill index clip, losing routing signal

## Concepts
- skill management
- Ollama server troubleshooting
- Zed AI providers
- OpenAI-compatible provider configuration

## Files
- `local-model-providers`
- `references/zed-ai-providers.md`

_Importance: 5 · Confidence: 1_
