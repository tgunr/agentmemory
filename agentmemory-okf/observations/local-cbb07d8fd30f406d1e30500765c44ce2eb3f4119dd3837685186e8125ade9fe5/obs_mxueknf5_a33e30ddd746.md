---
type: FileRead
title: Audit log HMAC-SHA256 chain design and AuditLog implementation
description: Read of an append-only, tamper-evident audit log spec/code for DESIGN.md section 8, GR-09
resource: agentmemory://observation/obs_mxueknf5_a33e30ddd746
tags: ["append-only audit log", "HMAC-SHA256 chain", "tamper-evident JSONL", "fail-closed writes", "canonical JSON", "exclusive file lock", "secret store key management", "fileread"]
timestamp: 2026-12-19T12:38:10.577709+00:00
source: agentmemory
session_id: local-cbb07d8fd30f406d1e30500765c44ce2eb3f4119dd3837685186e8125ade9fe5
importance: 7
confidence: 1
---
# Summary

The tool returned a security-critical audit log implementation that chains JSONL records with HMAC-SHA256 and keeps the signing key in the OS secret store. The design enforces fail-closed writes before irreversible actions and refuses to persist secret-looking fields. This matters because it defines tamper-evidence and the exact locking, canonicalization, and error-handling behavior any verifier or writer must match.

## Facts
- Design is an append-only tamper-evident JSONL audit log where each JSON line is chained to the previous via HMAC-SHA256 under audit.chain_key, which lives in the OS secret store so file edits alone cannot forge a valid chain.
- Fail-closed behavior: the log is written before an irreversible action; if the write fails the action must not happen.
- canonical_json uses sort_keys=True, separators=(",", ":"), ensure_ascii=False for deterministic serialization.
- GENESIS = "genesis"; _last_hmac returns GENESIS when the log file does not exist, otherwise reads the last entry.
- AuditLog.append(action, **fields) takes an exclusive lock on path.with_suffix(path.suffix + ".lock"), builds an entry with ts, action, prev_hmac and the supplied fields, computes hmac over the body excluding "hmac", then appends with flush and os.fsync and chmod 0o600.
- _FORBIDDEN_FIELDS includes password, cookie, cookies, otp, code, card, cvc, token, seed, hmac_key, chain_key; if any lowered field name contains one of these substrings it raises ValueError saying the audit log never stores secrets.
- Chain key must be at least 32 characters or ValueError; append wraps OSError/ValueError into AuditWriteError except the secret-field ValueError which is re-raised.
- Imports reference .errors.AuditWriteError and .locks.exclusive_lock; helper utcnow returns timezone-aware UTC and iso formats to seconds.

## Concepts
- append-only audit log
- HMAC-SHA256 chain
- tamper-evident JSONL
- fail-closed writes
- canonical JSON
- exclusive file lock
- secret store key management

_Importance: 7 · Confidence: 1_
