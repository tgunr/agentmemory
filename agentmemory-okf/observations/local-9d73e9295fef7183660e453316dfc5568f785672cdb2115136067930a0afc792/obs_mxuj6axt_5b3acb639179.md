---
type: Error
title: amazon-access init fails: secret-tool store BackendUnavailable
description: Initialization aborts when writing 'confirm.hmac_key' to the secret store via secret-tool (rc=1)
resource: agentmemory://observation/obs_mxuj6axt_5b3acb639179
tags: ["secret-tool / libsecret backend", "keyring secret storage", "BackendUnavailable exception handling", "CLI initialization (_ensure_keys / init command)", "HMAC key generation (token_hex)", "D-Bus secret service availability", "error"]
timestamp: 2026-12-19T14:46:59.297807+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 5
confidence: 1
---
# Summary

The amazon-access CLI initialization failed partway through _ensure_keys because the libsecret/secret-tool backend rejected the write of the 'confirm.hmac_key' secret with rc=1. This means no secret storage service (e.g. gnome-keyring/D-Bus session) is available in the current environment, so init cannot persist HMAC keys. Resolving this requires either a running secret service or configuring an alternative file/env backend in the secrets module.

## Facts
- Command run: ~/.venvs/amazon-access/bin/amazon-access init; echo "exit=$?" — CLI exited with code 1
- Exception: amazon_access.secrets.BackendUnavailable: secret-tool store failed for 'confirm.hmac_key' (rc=1)
- Call chain: cli.py:344 main_access() -> cli.py:125 _ensure_keys() -> store.set(name, _pysecrets.token_hex(32)) -> secrets.py:301 set() -> secrets.py:249 set() raises BackendUnavailable
- Failure occurs while generating/storing random HMAC keys (token_hex(32)) during init
- secret-tool (libsecret) store returned returncode 1, indicating the secret service/keyring backend is unavailable or unlocked-less
- Launcher script path: /home/davec/.venvs/amazon-access/bin/amazon-access

## Concepts
- secret-tool / libsecret backend
- keyring secret storage
- BackendUnavailable exception handling
- CLI initialization (_ensure_keys / init command)
- HMAC key generation (token_hex)
- D-Bus secret service availability

## Files
- `/home/davec/.venvs/amazon-access/bin/amazon-access`
- `/home/davec/.hermes/skills/integrations/amazon-access/scripts/amazon-access/src/amazon_access/cli.py`
- `/home/davec/.hermes/skills/integrations/amazon-access/scripts/amazon-access/src/amazon_access/secrets.py`

_Importance: 5 · Confidence: 1_
