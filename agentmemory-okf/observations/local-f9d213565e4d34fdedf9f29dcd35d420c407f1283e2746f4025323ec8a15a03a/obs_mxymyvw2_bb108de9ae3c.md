---
type: CommandRun
title: Hermes secrets docs: vault sources and precedence rules
description: Read Hermes user-guide secrets docs to understand external API key loading
resource: agentmemory://observation/obs_mxymyvw2_bb108de9ae3c
tags: ["Hermes secrets management", "Bitwarden Secrets Manager", "1Password op:// references", "secret source precedence", "agent profile aliasing", "environment variable override", "commandrun"]
timestamp: 2026-12-22T11:44:16.370927+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 4
confidence: 1
---
# Summary

The agent inspected Hermes documentation on secrets management to learn how API keys are loaded from external vaults at startup. The docs define supported providers, per-variable precedence rules, and per-agent preservation/aliasing behaviors. This informs configuration for central secret rotation while keeping per-agent overrides intact.

## Facts
- Hermes can pull API keys from external secret managers at process startup instead of storing them in ~/.hermes/.env; the secret manager bootstrap token lives in .env while other provider keys can stay in the manager and rotate centrally.
- Supported sources: Bitwarden Secrets Manager via lazy-installed bws CLI (free tier works), 1Password via op:// references using the official op CLI, and a Command helper for any CLI vault (keepassxc-cli, secret-tool, pass, custom scripts) that prints KEY=VALUE lines.
- Precedence: .env/shell wins by default; a source replaces an existing value only when override_existing is true (Bitwarden defaults true so central rotation works); explicitly mapped sources (env: map) beat bulk sources; within the same shape the first source in secrets.sources or registration order wins and later claims are skipped with a startup warning.
- No source can overwrite another source's bootstrap token such as BWS_ACCESS_TOKEN, and credentials injected by a source are labeled with origin, shown as (from Bitwarden) in setup flows and hermes model.
- secrets.preserve_existing lists env vars whose existing .env/shell value always wins even against override_existing true, intended for per-agent platform secrets like FEISHU_APP_SECRET and TELEGRAM_BOT_TOKEN.
- Agent aliasing is on by default (secrets.profile_alias: false disables): under a named agent, a vault secret named FOO_PROFILE also hydrates the canonical name for credential-shaped suffixes (*_API_KEY, *_TOKEN, *_SECRET, *_KEY, *_PASSWORD).

## Concepts
- Hermes secrets management
- Bitwarden Secrets Manager
- 1Password op:// references
- secret source precedence
- agent profile aliasing
- environment variable override

## Files
- `~/.hermes/hermes-agent/apps/docs/content/en/user-guide/secrets/index.md`
- `~/.hermes/hermes-agent/apps/docs/content/en/user-guide/secrets/bitwarden.md`
- `~/.hermes/hermes-agent/apps/docs/content/en/user-guide/secrets/command.md`
- `~/.hermes/hermes-agent/apps/docs/content/en/user-guide/secrets/onepassword.md`

_Importance: 4 · Confidence: 1_
