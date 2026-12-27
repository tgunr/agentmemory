---
type: CommandRun
title: Himalaya email envelope list filtered by keywords
description: Ran himalaya for default and gmail accounts, filtering subject/from for billing and service keywords
resource: agentmemory://observation/obs_my1r0mmt_bc3f23deeda0
tags: ["email filtering", "himalaya CLI", "inbox triage", "commandrun"]
timestamp: 2026-12-24T16:00:54.677501+00:00
source: agentmemory
session_id: local-d2acf493ff7a6080c7995747f45c5b54a53071f8d1427376844bce853327df42
importance: 3
confidence: 1
---
# Summary

Ran a filtered himalaya envelope listing across the default and gmail accounts to surface emails from billing and service providers. The default account returned several matching messages including USAA debit alerts and a Military Star sweepstakes notice. Results were truncated, so full coverage of both accounts is not confirmed.

## Facts
- Command: himalaya envelope list --account $a --page-size 150 for accounts "default" and "gmail"
- Filter keywords: Google Payments, Shopify Billing, Plex, Starlink, Fidelity, Military Star, USAA, [Gmail], FROM, VoIP, Google Notifications, TurnKey, Internxt, Termly
- Default account returned multiple matching envelopes (USAA debit alerts, Military Star sweepstakes, Internxt, etc.)
- Status ok, duration 2816ms, no error
- Output was truncated; gmail account results not visible in captured output

## Concepts
- email filtering
- himalaya CLI
- inbox triage

_Importance: 3 · Confidence: 1_
