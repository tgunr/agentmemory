---
type: CommandRun
title: Read amazon-access config.toml and list leftover profile files
description: grep of non-comment config lines plus ls of amazon-access dir; exit 1 from unmatched ms-playwright glob
resource: agentmemory://observation/obs_mxuvtt9w_cb6075f3dc25
tags: ["Hermes tool config", "TOML configuration", "spending limits", "Playwright auth profile", "run.lock cleanup", "shell exit code handling", "commandrun"]
timestamp: 2026-12-19T20:41:11.540863+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 3
confidence: 1
---
# Summary

The agent inspected the amazon-access Hermes configuration to confirm safety limits and listed leftover profile artifacts. The config enforces spending caps ($75 per order, $150 daily), empty address/payment allowlists, and pacing limits (2s delay, 30 pages max). The command was flagged as an error only because the ls glob for Playwright auth caches matched nothing; a stale run.lock file remains in the amazon-access directory.

## Facts
- Command: grep -vE '^\s*#' ~/.hermes/amazon-access/config.toml | grep -v '^$' | head -30; then ls -d ~/.hermes/amazon-access/* ~/Library/Caches/ms-playwright/.auth* 2>/dev/null
- Config values: region = "amazon.com", max_order_total = 75.00, max_daily_total = 150.00
- Config values: allowed_address_hashes = [], allowed_payment_labels = [] (both empty)
- Config values: confirm_ttl_minutes = 10, verify_ttl_hours = 12, request_delay_seconds = 2.0, max_pages_per_run = 30
- Leftover files found: /Users/davec/.hermes/amazon-access/config.toml and /Users/davec/.hermes/amazon-access/run.lock
- No ~/Library/Caches/ms-playwright/.auth* paths matched, causing ls exit code 1 and overall is_error = true

## Concepts
- Hermes tool config
- TOML configuration
- spending limits
- Playwright auth profile
- run.lock cleanup
- shell exit code handling

## Files
- `/Users/davec/.hermes/amazon-access/config.toml`
- `/Users/davec/.hermes/amazon-access/run.lock`

_Importance: 3 · Confidence: 1_
