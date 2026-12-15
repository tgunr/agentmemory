---
type: CommandRun
title: Himalaya CLI account and envelope listing
description: Attempting to list accounts and envelopes using himalaya CLI
resource: agentmemory://observation/obs_mwdm8wxc_794beb96fcae
tags: ["CLI configuration", "himalaya", "backend configuration", "commandrun"]
timestamp: 2026-11-12T14:01:12.620164+00:00
source: agentmemory
session_id: local-aa984cfd933ac53ee3216315035c0eb0ac2e7c81d43d6da9912e339a5052a2d1
importance: 3
confidence: 1
---
# Summary

The user attempted to list accounts and envelopes via the himalaya CLI. The operation failed because the default account lacks an 'auto' backend configuration, preventing envelope retrieval.

## Facts
- The 'default' account exists but has no backends configured.
- The command failed with exit code 1.
- Error: No backend matching `auto` is configured for this account.

## Concepts
- CLI configuration
- himalaya
- backend configuration

_Importance: 3 · Confidence: 1_
