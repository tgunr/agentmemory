---
type: file_edit
title: Patched telegram-bots skill: honeypot mode and LLM fallback diagnostics
description: Two patches applied to the telegram-bots skill document
resource: agentmemory://observation/obs_mw160zex_013a81a96cd9
tags: ["telegram-bots skill", "honeypot mode", "scam-baiting", "IOC harvesting", "deterministic tactic rotation", "dry_run_bait accounting", "LLM fallback logging", "max_tokens budget reasoning model", "file_edit"]
timestamp: 2026-11-03T20:53:54.629204+00:00
source: agentmemory
session_id: local-b81656e00a7f1ab34be63b7ef024d71aac7156f6cdcbdac7080fa93a8554ea52
importance: 6
confidence: 1
---
# Summary

Two patches were applied to the telegram-bots skill. The first inserts a full honeypot/scam-baiting mode section covering thresholds, turn caps, template-first drafting, deterministic tactic rotation, IOC harvesting, dry-run accounting, and safety guardrails, with a pointer to references/honeypot.md. The second expands the offline-testing guidance with diagnostics for silently swallowed LLM exceptions and the empty-completion budget issue in reasoning-fronted models.

## Facts
- Added a "Honeypot mode (scam-baiting)" section to the telegram-bots skill, inserted before the "Test handlers offline" section.
- Honeypot entry score is 0.85; continuation threshold drops to 0.72 once a conversation has started so a score dip does not swap personas mid-conversation.
- Honeypot is opt-in and off by default; allowlist/blocklist, is_bot checks, quiet hours, and daily cap still take precedence; hard max_bait_turns cap of 20 per contact.
- Design favors templates first and LLM second (a 90-second model round-trip is a tell); model path offered as an explicit flag.
- Tactics rotate deterministically via (turn + offset) % len(TACTICS) so link/company/wallet asks land early.
- Harvesting only, never fetching: URLs, domains, handles, emails, phones, BTC/ETH/TRON addresses, IBANs stored in a deduped table with first-seen timestamps.
- Dry runs advance the persona counter but not the daily reply cap — two counters and two action labels (bait vs dry_run_bait).
- Fictional identity only; sanitizer applies to bait lines; residual risk of account report must be stated to the user.
- Details, personas, tactic list, IOC patterns, accounting, and offline verification recipe live in references/honeypot.md.
- Added guidance that a draft/classify helper catching all exceptions and quietly returning a canned line hides a dead model path; must log the fallback with exception type.
- Empty completion from a reasoning-fronted model (Kilo kilo-auto/efficient) is a budget symptom, not an outage: at max_tokens <= 200 the model can spend the whole allowance thinking and return "". Use ~400 tokens for persona drafts and report probe as "ok (empty content)".

## Concepts
- telegram-bots skill
- honeypot mode
- scam-baiting
- IOC harvesting
- deterministic tactic rotation
- dry_run_bait accounting
- LLM fallback logging
- max_tokens budget reasoning model
- Telegram bot handlers

## Files
- `references/honeypot.md`

_Importance: 6 · Confidence: 1_
