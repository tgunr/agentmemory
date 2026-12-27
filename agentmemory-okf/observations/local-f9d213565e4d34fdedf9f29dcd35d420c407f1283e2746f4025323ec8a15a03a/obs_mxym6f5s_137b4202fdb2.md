---
type: CommandRun
title: Locate Hermes CLI credential and secrets handling files
description: Executed four grep/ls commands against the Hermes agent installation to map credential-related code and config.
resource: agentmemory://observation/obs_mxym6f5s_137b4202fdb2
tags: ["Hermes CLI", "credential management", "secrets vault", "OAuth authentication", "config secrets", "commandrun"]
timestamp: 2026-12-22T11:22:08.320261+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 3
confidence: 1
---
# Summary

An exploratory search was run to understand where the Hermes CLI handles credentials and secrets before making changes. The results reveal a modular credential architecture spread across dedicated modules (vault.py, secrets_cli.py, credential_lifecycle.py) and multiple provider-specific auth modules. This mapping is useful for locating the right file when modifying auth or secret behavior.

## Facts
- grep for 'credential' in ~/.hermes/hermes-agent/hermes_cli/main.py returned hits at lines 317, 872, 887, 941, 945, 947, 1545, and 1703, including imports of agent.anthropic_credentials.read_claude_code_credentials and is_claude_code_token_valid at lines 945-947.
- A listing of ~/.hermes/hermes-agent/hermes_cli/ showed credential/secret/vault modules: browser_credential.py, config_credential_values.py, config_key_notices.py, config_runtime_keys.py, config_secret_display.py, config_secret_refs.py, credential_lifecycle.py, credential_presence.py, git_credentials.py, onepassword_secrets_cli.py, runtime_provider_missing_key.py, secret_prompt.py, secrets_cli.py, _secrets_common.py, secret_snapshot.py, and vault.py.
- grep for 'credentials' in ~/.hermes/config.yaml produced no output, indicating no credentials stored directly in that config file.
- grep for 'hermes auth|credentials.json|secrets/README' matched auth-related modules including anon_auth.py, anon_sign_in_cli.py, auth_codex_browser.py, auth_codex.py, auth_commands.py, auth_nous.py, auth_oauth_grants.py, auth_oauth_pkce_plugin.py, auth_openrouter.py, and auth_plugin_providers.py (result was truncated by head).
- The command batch ran 4 terminal commands, exit code 0, total duration 1.81 seconds, status success.

## Concepts
- Hermes CLI
- credential management
- secrets vault
- OAuth authentication
- config secrets

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/main.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/vault.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/secrets_cli.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/credential_lifecycle.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/auth_commands.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/auth_codex.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/auth_nous.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/auth_openrouter.py`

_Importance: 3 · Confidence: 1_
