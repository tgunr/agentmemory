---
type: CommandRun
title: Himalaya folder subcommand unsupported
description: Attempted listing mail folders for default and gmail accounts
resource: agentmemory://observation/obs_my44qdxb_c4cb1e2cd816
tags: ["Himalaya CLI", "email folder listing", "commandrun"]
timestamp: 2026-12-26T08:00:23.807056+00:00
source: agentmemory
session_id: local-651e0c6b7c16f5b5e8ca2a56e683fc1a617aac75761124529c46ed8ff6fbe232
importance: 3
confidence: 1
---
# Summary

The command attempted to list mail folders for the default and gmail Himalaya accounts, but the installed CLI rejected `folder` as an unrecognized subcommand. This indicates the Himalaya version or command syntax needs to be checked before folder listing can proceed.

## Facts
- Command used /opt/homebrew/bin/himalaya with `folder list --account default` and `folder list --account gmail`
- Both invocations returned `error: unrecognized subcommand 'folder'`
- Installed Himalaya CLI does not support the `folder` subcommand in this invocation form
- Tool execution completed in 133 ms with exit code 0

## Concepts
- Himalaya CLI
- email folder listing

_Importance: 3 · Confidence: 1_
