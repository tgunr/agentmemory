---
type: CommandRun
title: Checked Himalaya CLI version and account listing command
description: Discovered the correct subcommand is "account", not "accounts"
resource: agentmemory://observation/obs_my0j1vkh_b18c0931793b
tags: ["Himalaya CLI", "email client configuration", "commandrun"]
timestamp: 2026-12-23T19:30:09.809523+00:00
source: agentmemory
session_id: local-dadda32ffc2d298019e66da46eca353a6ffff8da0fa6f750a566e109ee6f698b
importance: 2
confidence: 1
---
# Summary

The command verified the installed Himalaya CLI version and attempted to list configured accounts. The version check succeeded, but the account-listing command used the wrong plural form; the CLI expects "account" instead of "accounts".

## Facts
- Himalaya version is v2.1.0 on macOS aarch64
- Build features include smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, and pimdir
- Command "himalaya accounts list" failed with "unrecognized subcommand 'accounts'"
- Himalaya suggested the similar subcommand "account"

## Concepts
- Himalaya CLI
- email client configuration

_Importance: 2 · Confidence: 1_
