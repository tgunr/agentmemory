---
type: CommandRun
title: Inspect Hermes auth and webapp configuration
description: Checked ~/.hermes/.env, ~/.hermes/config.yaml, and ~/.hermes/webapp
resource: agentmemory://observation/obs_my1yq5q3_841ff4e56a27
tags: ["Hermes basic auth", "local environment configuration", "commandrun"]
timestamp: 2026-12-24T19:36:43.131021+00:00
source: agentmemory
session_id: local-00561ffb5ee29d64fc843c22f8911d4e99d349ad15ec96f11f0e5cfbc536eba8
importance: 2
confidence: 1
---
# Summary

A read-only inspection confirmed the local Hermes basic auth configuration and webapp state without exposing secret values. The auth section uses username admin with a hashed password, while public_url is unset.

## Facts
- ~/.hermes/.env contains HERMES_LOCAL_PASSWORD and HERMES_DUMP_REQUESTS variables
- ~/.hermes/config.yaml defines basic_auth with username admin and a password_hash
- ~/.hermes/config.yaml has public_url set to an empty string
- ~/.hermes/webapp contains launch HTML, native sign-in tokens, and a session token file

## Concepts
- Hermes basic auth
- local environment configuration

## Files
- `~/.hermes/.env`
- `~/.hermes/config.yaml`
- `~/.hermes/webapp`

_Importance: 2 · Confidence: 1_
