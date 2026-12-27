---
type: Search
title: Mapped vault CLI subcommands and browser_vault references in Hermes agent
description: Grep reconnaissance of ~/.hermes/hermes-agent to understand vault CLI structure and browser vault integration
resource: agentmemory://observation/obs_mxym6xqb_33f25d55016a
tags: ["CLI subcommands via argparse add_parser", "vault encryption and key storage (vault.key or OS keychain)", "browser vault integration", "secret redaction (redact_vault_values)", "password manager integration (1Password, Bitwarden)", "search"]
timestamp: 2026-12-22T11:22:32.387696+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 3
confidence: 1
---
# Summary

Ran three grep searches across the Hermes agent codebase to map the vault feature: discovered the vault CLI subcommand structure (add/list/rm/sources/key/migrate) and the set of modules involved in browser vault handling. This reconnaissance clarifies where vault storage, redaction, and password-manager integration live for subsequent work.

## Facts
- hermes_cli/vault.py registers subcommands via add_parser: 'add' (line 253), 'list' (line 263, metadata only never values), 'rm' (line 266, remove by handle), 'sources' (line 270, shows detected password managers 1Password/Bitwarden which are on automatically), 'key' (line 276, shows where local vault key is stored: vault.key file or OS keychain), and a 'migrate' subcommand (line 279).
- Grep for 'vault' in hermes_cli/main.py returned no matches, so vault is not wired in main.py directly.
- 10 files reference 'browser_vault': agent/browser_page_backend.py, agent/browser_page_registry.py, agent/file_safety.py, agent/redact_vault_values.py, agent/inline_tool_executors.py, gateway/session_vault_prompt.py, gateway/session_vault_code_card.py, hermes_cli/plugins_cmd_catalog.py, hermes_cli/plugins_registrars.py, hermes_cli/subcommands/vault.py.

## Concepts
- CLI subcommands via argparse add_parser
- vault encryption and key storage (vault.key or OS keychain)
- browser vault integration
- secret redaction (redact_vault_values)
- password manager integration (1Password, Bitwarden)

## Files
- `~/.hermes/hermes-agent/hermes_cli/vault.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/subcommands/vault.py`
- `/home/davec/.hermes/hermes-agent/agent/browser_page_backend.py`
- `/home/davec/.hermes/hermes-agent/agent/browser_page_registry.py`
- `/home/davec/.hermes/hermes-agent/agent/file_safety.py`
- `/home/davec/.hermes/hermes-agent/agent/redact_vault_values.py`
- `/home/davec/.hermes/hermes-agent/agent/inline_tool_executors.py`
- `/home/davec/.hermes/hermes-agent/gateway/session_vault_prompt.py`
- `/home/davec/.hermes/hermes-agent/gateway/session_vault_code_card.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/plugins_cmd_catalog.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/plugins_registrars.py`

_Importance: 3 · Confidence: 1_
