---
type: CommandRun
title: Scanned ~/.hermes for Telegram token and profile-route references
description: Recursive Python search across Hermes config, skills, sessions, and source files
resource: agentmemory://observation/obs_mucxanst_221666724a75
tags: ["Telegram bot token configuration", "gateway profile routing", "Hermes agent configuration", "recursive file search", "commandrun"]
timestamp: 2026-09-22T17:03:19.032619+00:00
source: agentmemory
session_id: 20260922_115857_40ab10
importance: 3
confidence: 1
---
# Summary

The command searched the Hermes home directory for references to Telegram bot token configuration and profile routing. The results show broad presence of token environment names and gateway profile-routing code, but no actual token values were printed. The truncation leaves the multiplex matches unconfirmed.

## Facts
- Command used a Python heredoc to search files under /Users/davec/.hermes for needles TELEGRAM_BOT_TOKEN, telegram_bot_token, telegram.bot_token, bot_token_env, profile_routes, gateway.profile_routes, and multiplex.
- TELEGRAM_BOT_TOKEN matched 164 files, including Hermes CLI gateway_setup_wizard.py, config.py, cli_info_mixin.py, and multiple skill index/cache files.
- telegram_bot_token matched 8 files, including hermes_cli/gateway_setup_wizard.py, setup_platforms.py, telegram_managed_bot.py, and worktree copies under .kilo/worktrees/foil-mailman.
- telegram.bot_token matched 2 files, both tests/hermes_cli/test_set_config_value.py.
- bot_token_env returned 0 matches.
- profile_routes matched 67 files, including gateway/profile_routing.py, gateway/config.py, gateway/run.py, gateway/session_identity.py, gateway/authz_mixin.py, and hermes_cli/profile_channels.py.
- gateway.profile_routes matched 21 files, with output truncated after that section.
- The multiplex search result was not visible because the command output was truncated.

## Concepts
- Telegram bot token configuration
- gateway profile routing
- Hermes agent configuration
- recursive file search

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/profile_routing.py`
- `/Users/davec/.hermes/hermes-agent/gateway/config.py`
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`
- `/Users/davec/.hermes/hermes-agent/gateway/session_identity.py`
- `/Users/davec/.hermes/hermes-agent/gateway/authz_mixin.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/gateway_setup_wizard.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/telegram_managed_bot.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/setup_platforms.py`
- `/Users/davec/.hermes/hermes-agent/tests/gateway/test_telegram_noise_filter.py`

_Importance: 3 · Confidence: 1_
