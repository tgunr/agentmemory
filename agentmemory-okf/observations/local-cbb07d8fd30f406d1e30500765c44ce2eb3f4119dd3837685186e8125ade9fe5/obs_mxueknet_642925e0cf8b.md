---
type: file_write
title: User-owned config module for Amazon access tool
description: Python config.py with spend caps, allowlists, and validation per DESIGN.md section 10
resource: agentmemory://observation/obs_mxueknet_642925e0cf8b
tags: ["configuration module", "spend caps", "prompt injection mitigation", "GR-04", "dataclass validation", "file_write"]
timestamp: 2026-12-19T12:38:10.565002+00:00
source: agentmemory
session_id: local-cbb07d8fd30f406d1e30500765c44ce2eb3f4119dd3837685186e8125ade9fe5
importance: 6
confidence: 1
---
# Summary

A Python configuration module was written that implements user-owned, secret-free configuration for the Hermes Amazon access tool. It enforces spend caps and allowlists exclusively through this file so a prompt-injected agent cannot raise its own cap (GR-04). The Config dataclass validates all values and exposes derived paths for audit, ledger, lock, and screenshots.

## Facts
- Config is a frozen dataclass with defaults: max_order_total=75.00, max_daily_total=150.00, region=amazon.com
- Spend caps and address/payment allowlists come only from this file; model cannot pass them as arguments (GR-04 prompt injection mitigation)
- KILL_SWITCH_ENV = "AMAZON_ACCESS_DISABLE"; DEFAULT_STATE_DIR = "~/.hermes/amazon-access"; DEFAULT_USER_AGENT identifies agent as hermes
- Validation rejects empty/invalid region, non-positive caps, max_order_total exceeding max_daily_total, and address hashes not matching sha256: plus 64 hex chars
- Derived path properties: audit_file, ledger_file, lock_file, screenshots_dir; with_state_dir() returns a copy with updated state directory

## Concepts
- configuration module
- spend caps
- prompt injection mitigation
- GR-04
- dataclass validation

_Importance: 6 · Confidence: 1_
