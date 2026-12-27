---
type: CommandRun
title: Cron mail monitor: Smithery breach + Google Cloud billing + VoIP low balance
description: Hermes Important-mail monitor cron result plus VoIP.ms low-balance notice
resource: agentmemory://observation/obs_my0wznpf_c3b6b54e21d6
tags: ["security breach", "API key rotation", "Google Cloud billing", "project suspension", "Sanoid Syncoid replication failure", "VoIP.ms low balance", "commandrun"]
timestamp: 2026-12-24T02:00:20.931281+00:00
source: agentmemory
session_id: local-870e002dca4e484b729d0c79aaa8916e2eb503b2bfed3c2257fb550beb705073
importance: 5
confidence: 1
---
# Summary

A cron-based important-mail monitor reported two urgent items: a Smithery security breach affecting account data (rotate API keys) and a Google Cloud billing account at risk of project suspension (verify payment). A lower-priority Sanoid/Syncoid replication failure on pve was also flagged. Separately, a VoIP.ms low-balance notice shows account 581289 at $9.21.

## Facts
- Smithery disclosed unauthorized access on Dec 16; database with account details (email, account name, API keys, connected service names) was reached; no evidence of exfiltration but not ruled out
- Action required: rotate Smithery API keys and review connected services
- Google Cloud billing account 0195AE-0A2C7D-ECD4BC past due/invalid payment; project "My First Project" (just-vent-403414) at risk of suspension
- Google Payments "info updated" and "payment received" notices arrived same morning; no confirmation mail; check console.cloud.google.com/billing/0195AE-0A2C7D-ECD4BC/settings
- Sanoid/Syncoid "Critical Issues" alert from pve at 00:00 today: errors in syncoid logs, several destination datasets on syncoid.polymicro.net inaccessible (replication failure)
- VoIP.ms account 581289 balance dropped below $10 threshold; current balance $9.21; refill at voip.ms/payment
- No mail from manager or family; no threads with direct questions waiting; all other mail automated/promotional

## Concepts
- security breach
- API key rotation
- Google Cloud billing
- project suspension
- Sanoid Syncoid replication failure
- VoIP.ms low balance

_Importance: 5 · Confidence: 1_
