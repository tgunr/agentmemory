---
type: Search
title: Located Hermes vault CLI and related vault code
description: Grep search in hermes_cli for vault subcommands and callbacks
resource: agentmemory://observation/obs_mxf24pcu_0ad2645ac2d4
tags: ["Hermes CLI vault", "vault CLI subcommands", "vault key storage", "vault unlock callbacks", "OS keychain", "search"]
timestamp: 2026-12-08T18:53:18.558115+00:00
source: agentmemory
session_id: local-928fbe6075ffb2e97fbcb7ceebe21f6140aaec2278e549395ac84fa8a7a481ea
importance: 5
confidence: 1
---
# Summary

A grep search across the hermes_cli Python files mapped the vault CLI surface and related vault code paths. It identified subcommands for listing, removing, and key storage details, plus modal and gateway callbacks for vault unlock and login/code prompts. This provides a quick map for further vault behavior inspection without reading every file.

## Facts
- The command ran from /Users/davec/.hermes/hermes-agent and searched hermes_cli Python files for vault-related parser, argument, function, and subcommand matches.
- hermes_cli/vault.py defines a list subcommand described as listing vault items with metadata only and never values.
- hermes_cli/vault.py defines an rm subcommand requiring an item handle and a key subcommand that shows where the local vault key is stored in a vault.key file or OS keychain.
- hermes_cli/vault.py also defines vault_command(args) and is imported into the main CLI via build_vault_parser from hermes_cli.subcommands.vault in hermes_cli/main.py.
- hermes_cli/cli_modal_mixin.py contains vault callbacks named _vault_unlock_callback, _vault_save_login_callback, and _vault_code_callback.
- hermes_cli/gateway_agent.py contains ask helpers named _ask_vault_unlock, _ask_vault_save_login, and _ask_vault_code.
- hermes_cli/profiles_initialization.py defines discard_unpublished_vault_key which takes an optional dict reference and returns None.

## Concepts
- Hermes CLI vault
- vault CLI subcommands
- vault key storage
- vault unlock callbacks
- OS keychain

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/vault.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/main.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_modal_mixin.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/gateway_agent.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/profiles_initialization.py`

_Importance: 5 · Confidence: 1_
