---
type: CommandRun
title: Hermes CLI diagnostic: version, vault, and secrets grep
description: execute_code ran 4 shell commands to inspect Hermes installation and vault state
resource: agentmemory://observation/obs_mxym8bps_8b0353580a42
tags: ["Hermes CLI", "vault credential management", "CLI secret storage", "commandrun"]
timestamp: 2026-12-22T11:23:37.168779+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 5
confidence: 1
---
# Summary

The agent executed a diagnostic script against the Hermes CLI to verify version, configuration path, vault contents, and search for YouTube or secrets references. It found three vault login entries but no third-party password manager CLIs, and no matches for the searched patterns in the CLI registrar files. This establishes the current Hermes environment state before any further changes.

## Facts
- Hermes Agent v1.0.8 (2026.9.24) · stable · local build a6a705983d77
- Install directory: /home/davec/.hermes/hermes-agent; env path: /home/davec/.hermes/.env
- Vault contains 3 login items: auth.aragil... (davec@mac.c...), rsync.net (fm1865b), Google (davec@carlt...)
- Neither 1Password nor Bitwarden CLI is installed
- Grep for YOUTUBE in ~/.hermes/hermes-agent and secrets/secrets_ in plugins_registrars.py returned no matches
- Command completed successfully with exit code 0; duration 14834ms

## Concepts
- Hermes CLI
- vault credential management
- CLI secret storage

## Files
- `/home/davec/.hermes/hermes-agent`
- `/home/davec/.hermes/.env`
- `~/.hermes/hermes-agent/hermes_cli/plugins_registrars.py`

_Importance: 5 · Confidence: 1_
