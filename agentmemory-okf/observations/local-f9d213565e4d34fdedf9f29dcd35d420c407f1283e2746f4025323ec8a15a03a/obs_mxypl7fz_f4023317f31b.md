---
type: CommandRun
title: Hermes vault list and sources queried via terminal
description: execute_code ran hermes vault list and hermes vault sources
resource: agentmemory://observation/obs_mxypl7fz_f4023317f31b
tags: ["Hermes vault", "credential management", "CLI secret storage", "commandrun"]
timestamp: 2026-12-22T12:57:37.007515+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 4
confidence: 1
---
# Summary

The agent executed a Python snippet using the hermes_tools terminal wrapper to list Hermes vault entries and available vault sources. Four login credentials were displayed with masked handles, identifiers, and origins, while 1Password and Bitwarden were reported as not installed. This confirms the Hermes vault is the active credential manager and reveals which external services have stored credentials.

## Facts
- hermes vault list returned 4 vault items with handles vault_ec5b…, vault_252e…, vault_a81d…, vault_1806…
- All items source: Hermes vault; kind: login
- Labels include auth.aragl…, rsync.net, Google (carltonc…), YouTube
- 1Password not installed; Bitwarden not installed
- Passwords are never shown; agent fills them server-side from the handle
- Command exited with code 0; duration 6.05 seconds

## Concepts
- Hermes vault
- credential management
- CLI secret storage

_Importance: 4 · Confidence: 1_
