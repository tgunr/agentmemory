---
type: CommandRun
title: List unique email senders from default account
description: Ran himalaya envelope list to extract and deduplicate sender names
resource: agentmemory://observation/obs_my1r0fz8_7bdddd197701
tags: ["email management", "himalaya CLI", "inbox triage", "commandrun"]
timestamp: 2026-12-24T16:00:46.052818+00:00
source: agentmemory
session_id: local-d2acf493ff7a6080c7995747f45c5b54a53071f8d1427376844bce853327df42
importance: 2
confidence: 1
---
# Summary

A terminal command listed up to 150 email envelopes from the default Himalaya account and extracted unique sender names. The result shows a broad mix of retail, newsletter, financial, service, and personal senders, indicating an active inbox with diverse subscription sources.

## Facts
- Command used himalaya envelope list with page-size 150 on default account
- Parsed sender field (4th column) and deduplicated with sort -u
- Returned approximately 80 unique sender names
- Senders include retail (Amazon, Harbor Freight, Tractor Supply), newsletters (Substack, Medium, Quora), financial (Fidelity, Robinhood, USAA), services (Microsoft, T-Mobile, USPS), and personal addresses
- Exit code 0, no errors, completed in 1961ms

## Concepts
- email management
- himalaya CLI
- inbox triage

_Importance: 2 · Confidence: 1_
