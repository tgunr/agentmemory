---
type: Search
title: Search results for 'gateway migrate' in Hermes agent repo
description: Post-tool search across /Users/davec/.hermes/hermes-agent for gateway migration commands and behavior
resource: agentmemory://observation/obs_mu5ff2a3_7e0c326f96ea
tags: ["gateway migration", "multiplex gateways", "per-profile gateways", "rollback manifest", "CLI preflight", "secret scoping", "adapter YAML bridge", "search"]
timestamp: 2026-09-17T11:08:28.100337+00:00
source: agentmemory
session_id: 20260917_060514_f04fa5
importance: 5
confidence: 1
---
# Summary

A repository-wide search traced how the Hermes gateway migration command is implemented, guarded, documented, and exposed through both CLI and web actions. The results clarify the multiplex versus standalone modes, rollback behavior, preflight behavior, and secret-scoping implications of multiplexing profiles.

## Facts
- The search returned 49 matching content lines across the Hermes agent repository for the pattern "gateway migrate".
- `hermes gateway migrate --multiplex` folds per-profile gateways onto one gateway; `--standalone` rolls back, with prior state recorded in MANIFEST_NAME under plan.default_home and manifest deletion used to start over.
- `hermes_cli/gateway_migrate.py` defines MIGRATE_COMMAND = "hermes gateway migrate --multiplex" and implements `hermes gateway migrate [--multiplex|--standalone] [--dry-run] [--yes]`.
- `hermes_cli/gateway.py` help text references folding every profile onto the gateway and a separate `hermes gateway migrate-legacy` command.
- `hermes_cli/web_routers/actions.py` runs `hermes gateway migrate --multiplex --yes` detached; the CLI re-runs preflight and a spawn failure returns HTTP 500 "Failed to start gateway migration".
- `gateway_migrate_guards.py` and `profile_channels.py` indicate an unattended update hook must not choose multiplex, and duplicate bot profiles block multiplex until resolved.
- `config_defaults.py` comments state that keeping per-profile gateways is the default and multiplex is an explicit request that always proceeds.
- `website/docs/developer-guide/gateway-internals.md` says secret reads fail closed via `agent.secret_scope.get_secret` raising `UnscopedSecretError` only after `set_multiplex_active(True)`; under multiplex adapter YAML never reaches `os.environ`, with `gateway/platforms/_shared.py::apply_yaml_bridge` seeding `PlatformConfig.extra`.

## Concepts
- gateway migration
- multiplex gateways
- per-profile gateways
- rollback manifest
- CLI preflight
- secret scoping
- adapter YAML bridge

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/platforms/base.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/gateway_multiplex_mode.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/gateway_migrate_guards.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/gateway.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_routers/actions.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/profile_channels.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/AGENTS.md`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/update_cmd_fleet.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config_defaults.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/gateway_migrate.py`
- `/Users/davec/.hermes/hermes-agent/website/docs/developer-guide/gateway-internals.md`

_Importance: 5 · Confidence: 1_
