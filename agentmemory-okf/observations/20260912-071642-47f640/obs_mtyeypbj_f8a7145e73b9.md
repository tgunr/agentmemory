---
type: FileRead
title: Kilo Gateway usage/credit balance API reference
description: Skill reference for querying a user's remaining Kilo balance, distinct from the models catalog
resource: agentmemory://observation/obs_mtyeypbj_f8a7145e73b9
tags: ["Kilo Gateway usage API", "tRPC batch endpoint", "credit balance and usage meter", "free versus paid model tiers", "CodexBar Kilo usage fetcher", "cron polling cadence", "fileread"]
timestamp: 2026-09-12T13:21:21.580078+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 2
confidence: 1
---
# Summary

The skill provider-catalogs includes a reference clarifying that Kilo's usage API is for a user's own credit balance, not model catalog or pricing. It documents a tRPC endpoint, useful procedures, free-tier behavior to avoid unnecessary balance calls, and a safe polling cadence.

## Facts
- Endpoint is POST https://app.kilo.ai/api/trpc, a tRPC batch endpoint, authenticated with KILOCODE_API_KEY as a Bearer token.
- user.getCreditBlocks returns totalBalance_mUsd in micro-USD, requiring division by 1e6 for dollars.
- kiloPass.getState returns currentPeriodUsageUsd plus base and bonus allowance for Kilo Pass.
- user.getAutoTopUpPaymentMethod returns auto-topup card status.
- Free tiers kilo-auto/free and kilo-auto/small should skip the balance call; only paid tiers frontier, balanced, and efficient warrant the trpc balance endpoint.
- No documented hard rate limit was found; 5-minute polling is suggested for a cron-driven usage meter.
- A Swift reference implementation in steipete/CodexBar at Sources/CodexBarCore/Providers/Kilo/KiloUsageFetcher.swift shows the exact request shape.

## Concepts
- Kilo Gateway usage API
- tRPC batch endpoint
- credit balance and usage meter
- free versus paid model tiers
- CodexBar Kilo usage fetcher
- cron polling cadence

## Files
- `references/kilo-usage-api.md`
- `/Users/davec/.hermes/skills/research/provider-catalogs/references/kilo-usage-api.md`

_Importance: 2 · Confidence: 1_
