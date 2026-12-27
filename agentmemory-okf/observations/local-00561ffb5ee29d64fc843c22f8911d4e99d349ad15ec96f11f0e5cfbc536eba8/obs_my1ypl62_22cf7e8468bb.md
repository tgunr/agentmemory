---
type: CommandRun
title: Scrypt password-hash audit across Hermes config files
description: Checked plaintext passwords in backups/profiles against stored hash; no matches found
resource: agentmemory://observation/obs_my1ypl62_22cf7e8468bb
tags: ["scrypt password hashing", "config secret audit", "Hermes profiles", "commandrun"]
timestamp: 2026-12-24T19:36:16.490591+00:00
source: agentmemory
session_id: local-00561ffb5ee29d64fc843c22f8911d4e99d349ad15ec96f11f0e5cfbc536eba8
importance: 4
confidence: 1
---
# Summary

A scrypt-based password verification script compared every plaintext password stored in Hermes config backups and profile configs against the hashed password in the main config. No plaintext candidate matched the hash, so the original password is not recoverable from those files.

## Facts
- Source hash extracted from /home/davec/.hermes/config.yaml (password_hash field, scrypt algorithm with n/r/p/salt/dk parameters)
- Searched /home/davec/.hermes/config.yaml.bak* and profiles ctc/free/systems/default config.yaml files for plaintext password fields
- Skipped values beginning with ${ (environment variable references)
- Result: no matching plaintext passwords found (output "done" only, no "MATCH" lines)

## Concepts
- scrypt password hashing
- config secret audit
- Hermes profiles

## Files
- `/home/davec/.hermes/config.yaml`
- `/tmp/hermes_hash_check2.py`

_Importance: 4 · Confidence: 1_
