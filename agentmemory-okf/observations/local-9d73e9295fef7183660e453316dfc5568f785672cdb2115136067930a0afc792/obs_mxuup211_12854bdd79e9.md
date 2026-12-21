---
type: Error
title: amazon-access init fails: secret-tool store rc=1 for confirm.hmac_key
description: Keyring backend unavailable while ensuring confirmation HMAC key
resource: agentmemory://observation/obs_mxuup211_12854bdd79e9
tags: ["secret-tool", "keyring backend", "BackendUnavailable", "amazon-access init", "secret storage", "confirm.hmac_key", "keyring lookup", "keyring 密钥存储", "error"]
timestamp: 2026-12-19T20:09:29.989865+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 6
confidence: 1
---
# Summary

The amazon-access init command failed while attempting to generate and store the confirm.hmac_key secret because secret-tool store returned rc=1 with BackendUnavailable. This means the environment's keyring/secret service backend is not usable, blocking initialization and likely the subsequent keyring lookup check. Investigating the Linux keyring/secret-tool session or service is required before init can succeed.

## Facts
- Command run: ~/.venvs/amazon-access/bin/amazon-access init, followed by secret-tool lookup for confirm.hmac_key; exited with status 1
- Traceback: cli.py line 344 main_access calls _ensure_keys(store); line 125 calls store.set(name, _pysecrets.token_hex(32))
- Failure raised in secrets.py line 249: BackendUnavailable("secret-tool store failed for 'confirm.hmac_key' (rc=1)")
- secrets.py line 301 delegates to self.backend.set(self.service, name, value) for the coerced secret name
- The command's error_message was "exit 1" and is_error=true
- The chained keyring presence check did not produce a success message, indicating secret-tool lookup also failed

## Concepts
- secret-tool
- keyring backend
- BackendUnavailable
- amazon-access init
- secret storage
- confirm.hmac_key
- keyring lookup
- keyring 密钥存储

## Files
- `~/.venvs/amazon-access/bin/amazon-access`
- `/home/davec/.hermes/skills/integrations/amazon-access/scripts/amazon-access/src/amazon_access/cli.py`
- `/home/davec/.hermes/skills/integrations/amazon-access/scripts/amazon-access/src/amazon_access/secrets.py`

_Importance: 6 · Confidence: 1_
