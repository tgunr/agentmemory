---
type: CommandRun
title: Explored Hermes CLI secrets, vault, and kanban worker env
description: Ran terminal commands to inspect hermes CLI help output and kanban_worker_env.py source
resource: agentmemory://observation/obs_mxymg791_6b478f284e8c
tags: ["Hermes CLI secret management", "Bitwarden 1Password integration", "environment variable allowlist", "kanban worker client", "commandrun"]
timestamp: 2026-12-22T11:29:44.629583+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 5
confidence: 1
---
# Summary

Inspected Hermes CLI help output for secrets and vault subcommands and read the kanban_worker_env.py source. The findings show Hermes integrates with Bitwarden and 1Password for secret injection, supports adding vault items of kinds login/payment/address, and uses a host-environment allowlist for kanban worker clients rather than scrubbing unknown variables.

## Facts
- `hermes secrets` supports subcommands: bitwarden (bw) and onepassword (op, 1password) for pulling API keys from external secret managers at startup instead of ~/.hermes/.env
- `hermes vault add` accepts `--kind {login,payment,address}` with interactive prompt when omitted
- `~/.hermes/hermes-agent/hermes_cli/kanban_worker_env.py` defines `_HOST_NAMES` frozenset of environment variable names treated as host plumbing (PATH, HOME, USER, SSH_AUTH_SOCK, SSL_CERT_FILE, etc.)
- kanban worker environment is an allowlist, not a scrub; dispatcher environment is reduced to host process plumbing and Hermes location before the claim is added to the assignee's gateway
- Command duration was 10383 ms with no errors

## Concepts
- Hermes CLI secret management
- Bitwarden 1Password integration
- environment variable allowlist
- kanban worker client

## Files
- `~/.hermes/hermes-agent/hermes_cli/kanban_worker_env.py`

_Importance: 5 · Confidence: 1_
