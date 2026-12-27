---
type: CommandRun
title: Hermes vault and browser config inspected via terminal
description: execute_code ran hermes vault list, vault key, and grepped ~/.hermes/config.yaml
resource: agentmemory://observation/obs_mxyp0sb9_3b86b7b90305
tags: ["Hermes vault", "credential storage", "browser configuration", "keychain", "commandrun"]
timestamp: 2026-12-22T12:41:44.277717+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 5
confidence: 1
---
# Summary

The agent executed a terminal command through the execute_code tool to inspect the Hermes vault configuration. It retrieved the list of 4 stored vault credentials, located the vault key file at /home/davec/.hermes/vault/vault.key, and extracted browser-related settings from ~/.hermes/config.yaml including the Chrome executable path and cloud provider settings. This establishes the local credential storage and browser automation configuration for the Hermes environment.

## Facts
- 4 vault items listed with source "Hermes vault" and kind "login"
- Vault labels include auth.aragl..., rsync.net, Google (carltonc...), YouTube (carltonc...)
- Vault key stored at /home/davec/.hermes/vault/vault.key with permissions 0600
- OS keychain unavailable; keychain feature not installed
- Passwords are never shown; agent fills them server-side from handle
- Browser config: cloud_provider browser-use, engine auto, executable_path /Applications/Google Chrome.app/Contents/MacOS/Google Chrome
- config.yaml tools list includes browser, clarify, code_execution, computer_use, connections, context_engine, cronjob, delegation, discord, discord_admin, file, image_gen, kanban
- Command completed successfully with exit code 0 in 6.32 seconds

## Concepts
- Hermes vault
- credential storage
- browser configuration
- keychain

## Files
- `~/.hermes/config.yaml`
- `/home/davec/.hermes/vault/vault.key`

_Importance: 5 · Confidence: 1_
