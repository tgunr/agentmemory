---
type: CommandRun
title: Inspect hermes update CLI flags and usage
description: Read-only help output for the Hermes updater command
resource: agentmemory://observation/obs_mxlymn6x_9652c30c3a76
tags: ["Hermes CLI", "hermes update", "self-update workflow", "install sync / uv.lock", "venv holder guard", "pre-update backup", "non-interactive CLI flags", "commandrun"]
timestamp: 2026-12-13T14:49:40.329241+00:00
source: agentmemory
session_id: 20261213_084704_10fa10
importance: 3
confidence: 1
---
# Summary

The agent ran `hermes update --help` to enumerate available update options. The output reveals a comprehensive updater supporting safe read-only inspection (--check, --plan, --list-venv-holders), backup control, non-interactive mode, branch/channel switching, and gateway IPC prompts. A persistent install sync warning indicates npm/venv drift that would require `hermes pm install` to resolve.

## Facts
- Warning printed at startup: install out of sync — npm not installed or outdated, venv out of sync with uv.lock; remedy is `hermes pm install`
- Purpose: pull latest git changes and reinstall dependencies
- Flags: -h/--help, --gateway, --check, --plan, --list-venv-holders, --no-backup, --backup, --yes/-y, --keep-stash, --branch NAME, --switch-branch, --force, --force-venv, --set-channel CHANNEL, --install-id, --channel CHANNEL, --no-gateway-restart
- --gateway uses file-based IPC for prompts instead of stdin (used internally by /update)
- --check verifies whether an update is available without installing
- --plan shows update plan read-only: install kind (git/docker/nix), every running Hermes service across all profiles with supervisor and running code version, and restart method; safe on a live fleet
- --list-venv-holders prints Windows venv-holder guard processes as JSON [{pid, exe, argv, kind}] and exits 0 when free, 3 when holders present; kind is gateway / backend (Desktop serve) / hermes:<subcommand> / python; always [] off Windows
- --no-backup skips all pre-update backups (quick state snapshot + full zip), overriding updates.pre_update_backup
- --backup forces full pre-update backup (quick state snapshot + HERMES_HOME zip)
- --yes/-y accepts config-migration and stash-restore prompts, skips fork-upstream prompt without adding a remote, skips API-key entry (run `hermes config migrate` separately)
- --keep-stash does not re-apply local changes after update; uncommitted changes are still stashed
- Command completed with exit code 0 in 2121ms

## Concepts
- Hermes CLI
- hermes update
- self-update workflow
- install sync / uv.lock
- venv holder guard
- pre-update backup
- non-interactive CLI flags

_Importance: 3 · Confidence: 1_
