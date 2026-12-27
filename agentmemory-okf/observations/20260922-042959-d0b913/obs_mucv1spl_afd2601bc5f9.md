---
type: file_write
title: Created openwarp-providers skill for BYOP/keychain debugging
description: Skill encapsulates OpenWarp provider config, keychain, and 401 diagnosis knowledge
resource: agentmemory://observation/obs_mucv1spl_afd2601bc5f9
tags: ["OpenWarp BYOP providers", "Kilo gateway 401 diagnosis", "macOS keychain secrets", "provider authentication debugging", "file_write"]
timestamp: 2026-09-22T16:00:26.262436+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

A new skill was created capturing accumulated knowledge about debugging OpenWarp BYOP/Kilo provider errors, keychain secrets, 401 diagnosis, and verification workflows. This consolidates hard-won debugging experience into a reusable reference.

## Facts
- Skill "openwarp-providers" created successfully via skill_manage
- Covers config surfaces: ~/.openwarp/settings.toml live config, agents.warp_agent providers[], agents.byop last_used_model_id
- Documents 401 signatures: PAID_MODEL_AUTH_REQUIRED means no credential attached; INVALID_TOKEN means bad key; valid key returns 200
- Keychain: service dev.openwarp.OpenWarp, account AgentProviderSecrets JSON map plus per-provider generic-password items keyed by provider uuid
- Verification workflow: curl models, POST responses three ways, hash-compare keychain secret, quit app before edits, end-to-end proof
- Gotchas: Rust TOML accepts multi-line inline tables python tomllib rejects; BYOP logic ships in binary not source; never echo API keys

## Concepts
- OpenWarp BYOP providers
- Kilo gateway 401 diagnosis
- macOS keychain secrets
- provider authentication debugging

_Importance: 5 · Confidence: 1_
