---
type: file_write
title: Confirmation token module with HMAC signing and single-use nonce
description: Python implementation of summary-bound, expiring confirmation tokens (GR-02, GR-03, GR-18)
resource: agentmemory://observation/obs_mxuellsf_1c769424d3fd
tags: ["HMAC-SHA256 token signing", "single-use nonce confirmation tokens", "summary hash binding", "time-limited expiration (TTL)", "file_write"]
timestamp: 2026-12-19T12:38:55.119452+00:00
source: agentmemory
session_id: local-cbb07d8fd30f406d1e30500765c44ce2eb3f4119dd3837685186e8125ade9fe5
importance: 7
confidence: 1
---
# Summary

A Python module was written that implements confirmation tokens for dry-run approvals. Tokens are HMAC-signed over the summary hash, nonce, and expiry, binding them to a specific summary and making them single-use and time-limited. The authority separates minting (CLI-side, with secret key) from verification, preventing the model from forging tokens.

## Facts
- Token version is "amz1" with default TTL of 10 minutes
- HMAC key must be at least 32 characters and is held only in the OS secret store
- Token format: version.expires_at.nonce.sha256_digest.hmac_signature
- Signed message: "amz1|summary_hash|nonce|expires_at" using HMAC-SHA256
- ConfirmationToken dataclass has encode() and parse() classmethods with strict validation
- parse() rejects malformed tokens, non-integer expiry, and invalid hex digests
- mint() requires summary_hash to start with "sha256:" and be exactly 71 chars
- Custom exceptions TokenExpired and TokenInvalid are imported from .errors
- Nonce is single-use via ledger; model cannot mint tokens (no key access, no TTY)

## Concepts
- HMAC-SHA256 token signing
- single-use nonce confirmation tokens
- summary hash binding
- time-limited expiration (TTL)

## Files
- `confirmation_tokens.py`

_Importance: 7 · Confidence: 1_
