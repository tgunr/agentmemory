---
type: FileRead
title: Kilo Gateway usage/balance API reference
description: Reference for checking a user’s remaining Kilo credit balance, distinct from the models/pricing catalog.
resource: agentmemory://observation/obs_mtyf0etm_a23cbe34b117
tags: ["Kilo Gateway", "tRPC batch endpoint", "usage credit balance", "free vs paid model detection", "CodexBar KiloUsageFetcher", "fileread"]
timestamp: 2026-09-12T13:22:41.285779+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

The file documents a separate Kilo Gateway usage/credit-balance API for building a usage meter or dashboard, not the models catalog or pricing reference. It gives the tRPC endpoint, key procedures and fields, a reference implementation location, and guidance to avoid unnecessary balance calls for free models.

## Facts
- Endpoint is POST https://app.kilo.ai/api/trpc, a tRPC batch endpoint; auth uses the same KILOCODE_API_KEY as the gateway, stored in ~/.hermes/.env and sent as a Bearer token.
- Useful confirmed procedures: user.getCreditBlocks returns totalBalance_mUsd (micro-USD; divide by 1e6 for dollars), kiloPass.getState returns currentPeriodUsageUsd plus base and bonus allowance for the Kilo Pass tier, and user.getAutoTopUpPaymentMethod returns auto-topup card status.
- Reference implementation is in steipete/CodexBar (MIT), Sources/CodexBarCore/Providers/Kilo/KiloUsageFetcher.swift; re-cloning to /tmp is recommended to read exact request shape.
- Before calling the balance API, check the active model from model.default or hermes config get model.default; free models kilo-auto/free and key-only kilo-auto/small should skip the balance call and report token counts from Hermes state.db or /usage.
- Paid tiers frontier, balanced, and efficient warrant the tRPC balance endpoint; no documented hard rate limit, with 5-minute polling considered safe for a cron usage meter.

## Concepts
- Kilo Gateway
- tRPC batch endpoint
- usage credit balance
- free vs paid model detection
- CodexBar KiloUsageFetcher

## Files
- `/Users/davec/.hermes/skills/research/provider-catalogs/references/kilo-usage-api.md`

_Importance: 3 · Confidence: 1_
