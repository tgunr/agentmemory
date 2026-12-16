---
type: CommandRun
title: Identify leaked HF_TOKEN in configuration files
description: Scanning local kilo configuration and backup files for credentials
resource: agentmemory://observation/obs_mxotqkrm_3a05230a3b32
tags: ["credential leakage", "secret scanning", "HF_TOKEN", "commandrun"]
timestamp: 2026-12-15T14:56:04.258552+00:00
source: agentmemory
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
importance: 8
confidence: 1
---
# Summary

A Python script was executed to cross-reference a leaked Hugging Face token against known configuration and backup files. The search confirmed that the token is present in the primary kilo.jsonc file and multiple backup copies (.bak files).

## Facts
- The token from /tmp/hf-leaked.tokens was found in multiple files.
- Affected files include /Users/davec/.config/kilo/kilo.jsonc and several backup versions.
- The token is stored under the key "HF_TOKEN".

## Concepts
- credential leakage
- secret scanning
- HF_TOKEN

## Files
- `/tmp/hf-leaked.tokens`
- `/Users/davec/.config/kilo/kilo.jsonc`
- `/Users/davec/.config/kilo/kilo.jsonc.bak-aux-20260927`
- `/Users/davec/.config/kilo/kilo.jsonc.bak-20261016083723`
- `/Users/davec/.config/kilo/kilo.jsonc.bak-uncensored-20261023144209`
- `/Users/davec/.config/.kilo/worktrees/plain-tango/kilo/kilo.jsonc`

_Importance: 8 · Confidence: 1_
