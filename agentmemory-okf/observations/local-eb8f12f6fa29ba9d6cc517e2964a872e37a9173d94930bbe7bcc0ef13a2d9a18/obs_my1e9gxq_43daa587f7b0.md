---
type: CommandRun
title: Checked macOS keychain secret presence for hermes-amazon
description: session.cookies and session.meta missing; confirm.hmac_key and audit.chain_key present
resource: agentmemory://observation/obs_my1e9gxq_43daa587f7b0
tags: ["macOS keychain", "secret presence check", "session authentication", "audit chain key", "commandrun"]
timestamp: 2026-12-24T10:03:52.190273+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 4
confidence: 1
---
# Summary

A terminal command queried the macOS keychain for four hermes-amazon entries. The session cookie and session metadata entries are absent, while the confirmation HMAC key and audit chain key are present. This indicates the Amazon session needs to be established or restored, but signing and audit keys are available.

## Facts
- macOS keychain service: hermes-amazon
- account session.cookies: missing
- account session.meta: missing
- account confirm.hmac_key: present
- account audit.chain_key: present
- No secret values were displayed

## Concepts
- macOS keychain
- secret presence check
- session authentication
- audit chain key

_Importance: 4 · Confidence: 1_
