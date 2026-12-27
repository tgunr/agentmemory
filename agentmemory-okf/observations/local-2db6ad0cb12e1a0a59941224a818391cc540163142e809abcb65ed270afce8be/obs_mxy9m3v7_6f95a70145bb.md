---
type: CommandRun
title: List recent email envelopes via himalaya
description: Routine inbox listing, 60 envelopes, output truncated
resource: agentmemory://observation/obs_mxy9m3v7_6f95a70145bb
tags: ["email triage", "himalaya CLI", "commandrun"]
timestamp: 2026-12-22T05:30:25.171809+00:00
source: agentmemory
session_id: local-2db6ad0cb12e1a0a59941224a818391cc540163142e809abcb65ed270afce8be
importance: 2
confidence: 1
---
# Summary

Ran himalaya to list the 60 most recent envelopes in the default account. Output was truncated to the last 45 lines, showing a mix of promotional, newsletter, shipping, and account-notification emails from Dec 21 2026. No errors; routine inbox triage.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 60
- Returned ~60 email envelopes dated around 2026-12-21
- Senders include Amazon, Brian Roemmele, Etsy, BackerHome, Firecore, AAA Visa, A&D Propane, Military Star, Robinhood, Optery, Product Hunt, ROCKLER, Politicrossing, KSGadgets, ACME DOLL
- Subjects span shipping confirmations, newsletters, promos, security/login alerts, giveaways
- Output truncated (tail -45) so full list not captured

## Concepts
- email triage
- himalaya CLI

_Importance: 2 · Confidence: 1_
