---
type: CommandRun
title: Inspect amazon-access cli.py order command implementation
description: Read cli.py lines 185-300 via terminal sed to examine main_orders and formatting
resource: agentmemory://observation/obs_my1go7hm_7ccbe600f68e
tags: ["Python CLI", "argparse command parsing", "Playwright browser runtime", "session store and audit logging", "locked execution with RunLock", "JSON error serialization", "commandrun"]
timestamp: 2026-12-24T11:11:19.018300+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 2
confidence: 1
---
# Summary

The agent inspected the order command implementation in amazon-access cli.py to understand command dispatch, runtime construction, locking, error handling, and output formatting. This is routine source-reading context for later changes to CLI behavior.

## Facts
- The command ran sed -n 185,300p on cli.py in the amazon-access source directory.
- build_parser is assigned to build_orders_parser and main_orders parses orders subcommands for list and order details.
- main_orders accepts argv, runtime_factory, session_store, config, stdout, stderr, and environ and applies AMAZON_ACCESS_DISABLE=1 as a disabled runtime check.
- Configuration is loaded, optionally overridden with region and headless settings, then a session store and audit object are prepared when audit is enabled.
- A RunLock wraps OrderLookup, which uses open_playwright_runtime and calls list_recent_orders or get_order_details based on the parsed command.
- Results are emitted as indented JSON with args.json or through print_human otherwise.
- Error handling maps AmazonToolError through print_error, converts BackendUnavailable into SecretStoreError, and returns 1 for ValueError.
- print_error emits JSON via exc.to_dict when requested or an error line with code, optional screenshot, and html dump details.
- print_human summarizes order counts, region, pages fetched, and more availability, then delegates to _print_order.
- The observed output was truncated partway through _print_order after printing order id, date, and total formatting logic.

## Concepts
- Python CLI
- argparse command parsing
- Playwright browser runtime
- session store and audit logging
- locked execution with RunLock
- JSON error serialization

## Files
- `~/.hermes/amazon-access-src/amazon-access/src/amazon_access/cli.py`

_Importance: 2 · Confidence: 1_
