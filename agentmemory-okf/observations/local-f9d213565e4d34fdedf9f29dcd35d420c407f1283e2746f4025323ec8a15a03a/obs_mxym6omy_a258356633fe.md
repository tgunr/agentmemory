---
type: discovery
title: Inspect hermes secrets CLI and Bitwarden subcommand wiring
description: Read ~/.hermes/hermes-agent/hermes_cli/secrets_cli.py and grepped CLI command registrations
resource: agentmemory://observation/obs_mxym6omy_a258356633fe
tags: ["Bitwarden secrets CLI", "PEP 562 lazy module attribute", "argparse subcommand registration", "cryptography import avoidance", "hermes secrets setup wizard", "discovery"]
timestamp: 2026-12-22T11:22:20.602475+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 4
confidence: 1
---
# Summary

An agent inspected the hermes CLI secrets CLI implementation to understand Bitwarden secret handling and command registration. The code shows a lazy import design to keep the module crypto-free at import time, plus a setup wizard for Bitwarden credentials.

## Facts
- secrets_cli.py is the CLI handler for "hermes secrets bitwarden ..." subcommands; it imports shared helpers from hermes_cli._secrets_common (arg, cfg_str, cli_version, console_safe, disable_secret_source, flag, print_status_panel, print_table, prompt_index, register_subcommands, require_enabled, rotate_token, secret_cli_env, section_cfg, yn).
- It imports get_env_path, load_config, save_config, save_env_value from hermes_cli.config and masked_secret_prompt from hermes_cli.secret_prompt.
- Default access token env var is BWS_ACCESS_TOKEN; a warning fires when a token doesn't start with '0.' (likely not a BSM access token).
- Module uses PEP 562 lazy __getattr__ for the "bw" attribute so the bitwarden backend (agent.secret_sources.bitwarden, crypto payload) is imported on first attribute access, avoiding an eager cryptography import — referenced as self-lock issue #86781.
- Tests monkeypatch secrets_cli._bws_version (old binding of cli_version) and secrets_cli.bw; register_cli attaches the "bitwarden" subcommand tree including an interactive "setup" wizard (install bws, store access token, select project; flags --project-id, --access-token, --server-url).
- Grep results for "secrets" references and "hermes secrets" usage were truncated at 4000 chars per command.

## Concepts
- Bitwarden secrets CLI
- PEP 562 lazy module attribute
- argparse subcommand registration
- cryptography import avoidance
- hermes secrets setup wizard

## Files
- `~/.hermes/hermes-agent/hermes_cli/secrets_cli.py`

_Importance: 4 · Confidence: 1_
