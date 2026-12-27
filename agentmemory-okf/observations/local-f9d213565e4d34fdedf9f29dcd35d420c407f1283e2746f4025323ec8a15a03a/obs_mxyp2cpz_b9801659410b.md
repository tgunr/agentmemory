---
type: CommandRun
title: browser_vault list retrieved 4 stored credentials
description: Local vault query via post_tool_call hook
resource: agentmemory://observation/obs_mxyp2cpz_b9801659410b
tags: ["password vault", "credential storage", "browser_vault", "commandrun"]
timestamp: 2026-12-22T12:42:57.383442+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 2
confidence: 1
---
# Summary

The browser_vault tool listed four stored login credentials from the local backend. All entries are available and include email or username identifiers for services such as auth.araglegal.com, rsync.net, Google, and YouTube.

## Facts
- Tool browser_vault executed action "list" successfully in 636ms with no error
- 4 vault items returned: auth.araglegal.com (davec@mac.com), rsync.net (fm1865b), Google carltontc.com (davec@carltontc.com), YouTube (davec@carltontc.com)
- All items backend: local, kind: login, available: true
- Handles: vault_ec5b37d77779, vault_252e1549093d, vault_a81ddf4a7d04, vault_1806964de35e

## Concepts
- password vault
- credential storage
- browser_vault

_Importance: 2 · Confidence: 1_
