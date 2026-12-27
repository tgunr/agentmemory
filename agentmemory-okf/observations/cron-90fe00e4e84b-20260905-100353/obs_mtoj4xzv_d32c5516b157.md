---
type: CommandRun
title: himalaya template send CLI help
description: Ran help for himalaya template send from /tmp and captured the first 25 lines.
resource: agentmemory://observation/obs_mtoj4xzv_d32c5516b157
tags: ["himalaya CLI", "email template sending", "MIME message", "TOML configuration", "command-line help", "commandrun"]
timestamp: 2026-09-05T15:20:29.459737+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 2
confidence: 1
---
# Summary

Inspected himalaya's template send subcommand help to confirm usage and options. The command sends compiled MIME templates and saves a sent copy, with account and configuration overrides available; the captured output was limited to the first 25 lines.

## Facts
- The command was run in /tmp with stdout and stderr piped through head -25; exit code was 0.
- himalaya template send sends a template, compiles it into a MIME message before sending, and saves a copy to the sent folder.
- For raw messages, the help output says to use the message send command instead.
- Usage is: himalaya template send [OPTIONS] [TEMPLATE]...; TEMPLATE is the raw template including headers and MML body.
- Option -a or --account NAME overrides the default account; an account name corresponds to an entry in the root-level TOML configuration file.
- Option -c or --config PATH overrides the default configuration file path; paths are shell-expanded then canonicalized; if the first path is not a valid file, a wizard proposes creating the configuration file; other paths are merged with the first.
- The help output was truncated by head -25, so later options or descriptions may be missing.

## Concepts
- himalaya CLI
- email template sending
- MIME message
- TOML configuration
- command-line help

_Importance: 2 · Confidence: 1_
