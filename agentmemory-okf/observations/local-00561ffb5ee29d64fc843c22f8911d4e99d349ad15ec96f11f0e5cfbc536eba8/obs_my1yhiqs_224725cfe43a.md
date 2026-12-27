---
type: discovery
title: No .env password candidate matches config.yaml password_hash
description: Scrypt hash comparison against four *_PASSWORD env values all returned no-match
resource: agentmemory://observation/obs_my1yhiqs_224725cfe43a
tags: ["scrypt password hashing", "password mismatch diagnosis", "config.yaml authentication", "discovery"]
timestamp: 2026-12-24T19:30:00.100398+00:00
source: agentmemory
session_id: local-00561ffb5ee29d64fc843c22f8911d4e99d349ad15ec96f11f0e5cfbc536eba8
importance: 6
confidence: 1
---
# Summary

A diagnostic scrypt comparison was run between the password_hash in config.yaml and every PASSWORD/PASS-named value in .env. None of the four candidate passwords produced a matching digest, indicating the configured hash does not correspond to any currently stored env password.

## Facts
- Config hash format: scrypt with N=16384, r=8, p=1, salt and dk base64-encoded
- Hash prefix observed: scrypt$16384$8$1$VyZxPGnk4GAIX...
- Candidates tested: EMAIL_PASSWORD, DOCMOST_PASSWORD, HERMES_LOCAL_PASSWORD, HERMES_WEB_PASSWORD
- All four candidates returned "no" (no match)
- Script written to /tmp/hermes_hash_check.py; reads /home/davec/.hermes/config.yaml and /home/davec/.hermes/.env

## Concepts
- scrypt password hashing
- password mismatch diagnosis
- config.yaml authentication

## Files
- `/home/davec/.hermes/config.yaml`
- `/home/davec/.hermes/.env`
- `/tmp/hermes_hash_check.py`

_Importance: 6 · Confidence: 1_
