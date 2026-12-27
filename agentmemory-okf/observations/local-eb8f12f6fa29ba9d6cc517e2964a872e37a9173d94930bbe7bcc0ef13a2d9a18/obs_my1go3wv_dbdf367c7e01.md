---
type: CommandRun
title: Inspected amazon-access CLI helpers and config defaults
description: Read cli.py helper functions and config.py constants to understand secret storage, audit logging, and spend caps
resource: agentmemory://observation/obs_my1go3wv_dbdf367c7e01
tags: ["keychain secret store", "audit log chain", "spend caps", "prompt injection resistance", "frozen dataclass config", "tomllib config parsing", "Amazon Agent Terms user agent", "GR-04", "commandrun"]
timestamp: 2026-12-24T11:11:14.383339+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 4
confidence: 1
---
# Summary

Ran sed and grep to inspect cli.py helper functions and config.py constants in the amazon-access source tree. The code shows a keychain-backed secret store, an audit log keyed by a chain secret, and a frozen Config dataclass holding spend caps and allowlists that the model cannot modify. This confirms the design guard against prompt-injected spend changes.

## Facts
- cli.py `_store()` builds a KeychainSecretStore using MacKeychainBackend on Darwin and LinuxSecretServiceBackend otherwise.
- cli.py `default_session_store()` returns a SessionStore wrapping a KeychainSecretStore with the same platform-specific backend.
- cli.py `_audit()` fetches AUDIT_CHAIN_KEY via `store.get_required(SecretName.AUDIT_CHAIN_KEY)` and constructs AuditLog(config.audit_file, key).
- config.py is documented as user-owned, secret-free configuration (DESIGN.md section 10); spend caps and address/payment allowlists come only from this file so the model cannot raise its own cap via arguments (GR-04 prompt-injection resistance).
- config.py defines DEFAULT_STATE_DIR "~/.hermes/amazon-access", DEFAULT_REGION "amazon.com", KILL_SWITCH_ENV "AMAZON_ACCESS_DISABLE", and a DEFAULT_USER_AGENT ending in "Agent/hermes" for truthful agent identification under Amazon Agent Terms.
- Config is a frozen dataclass with region, max_order_total Decimal("75.00"), max_daily_total Decimal("150.00"), allowed_address_hashes (sha256 hashes of normalized shipping addresses; empty tuple means refuse all), and exact checkout payment labels.
- `_money()` validates a positive Decimal quantized to 0.01 and raises ConfigError for invalid values; `default_home()` honors the AMAZON_ACCESS_HOME environment variable.

## Concepts
- keychain secret store
- audit log chain
- spend caps
- prompt injection resistance
- frozen dataclass config
- tomllib config parsing
- Amazon Agent Terms user agent
- GR-04

## Files
- `~/.hermes/amazon-access-src/amazon-access/src/amazon_access/cli.py`
- `~/.hermes/amazon-access-src/amazon-access/src/amazon_access/config.py`

_Importance: 4 · Confidence: 1_
