---
type: CommandRun
title: Himalaya envelope list CLI help inspected
description: Terminal help query for /opt/homebrew/bin/himalaya envelope list during a cron task
resource: agentmemory://observation/obs_my09esn9_7b19451eafbc
tags: ["himalaya CLI", "envelope listing", "TOML configuration", "mailbox aliases", "commandrun"]
timestamp: 2026-12-23T15:00:16.389072+00:00
source: agentmemory
session_id: local-a8f89beb762fc93265eed5359e49c8836c77f8f0f7cf23ef61b26a28a212f077
importance: 2
confidence: 1
---
# Summary

The agent inspected the help output for the himalaya CLI's envelope list command to learn its options and defaults. This informs how emails will be listed and filtered in the upcoming task, including pagination, mailbox alias handling, and recipient rendering.

## Facts
- Command run: /opt/homebrew/bin/himalaya envelope list --help 2>&1 | head -50, exit code 0, duration 278ms, no error
- himalaya envelope list lists envelopes for the active account, ordered by date descending (newest first); envelope search filters/sorts using the shared search query DSL
- Options: -m/--mailbox (alias lookup case-insensitively against [mailbox.alias], inbox alias used by default), -p/--page (default 1), -s/--page-size (merged envelope.list.page-size config, hard fallback 25), -w/--max-width, -r/--recipient (To: instead of From:), --has-attachment (opt-in, may cost extra lookup per envelope), -c/--config (TOML paths, colon-delimited, HIMALAYA_CONFIG env), -a/--account
- Configuration is TOML with root-level account entries and a [mailbox.alias] table

## Concepts
- himalaya CLI
- envelope listing
- TOML configuration
- mailbox aliases

_Importance: 2 · Confidence: 1_
