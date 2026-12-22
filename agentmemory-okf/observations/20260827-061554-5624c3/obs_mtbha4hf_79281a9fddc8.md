---
type: CommandRun
title: Extracted PayPal statements via SSH on pro.local
description: Unzipped paypal-2026.zip into finance documents directory
resource: agentmemory://observation/obs_mtbha4hf_79281a9fddc8
tags: ["SSH remote execution", "unzip archive extraction", "PayPal financial statements", "finance document ingestion", "commandrun"]
timestamp: 2026-08-27T12:07:31.633290+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 3
confidence: 1
---
# Summary

An SSH command to pro.local created a PayPal 2026 raw data directory under Documents/Finance/USAA, unzipped paypal-2026.zip into it, and listed the result. Seven monthly PayPal statement PDFs from 2026 were successfully extracted, preparing the documents for downstream processing.

## Facts
- SSH command executed on host pro.local as user davec
- Created directory ~/Documents/Finance/USAA/raw/paypal-2026
- Extracted ~/Downloads/paypal-2026.zip into that directory
- 7 PayPal statement PDFs extracted, covering Jan–Jul 2026 (missing only Aug if applicable)
- Files: statement-Apr, statement-Feb, statement-Jan, statement-Jul, statement-Jun, statement-Mar, statement-May 2026
- Each PDF is approximately 271–274 KB
- Command exit code was 0 with no error

## Concepts
- SSH remote execution
- unzip archive extraction
- PayPal financial statements
- finance document ingestion

## Files
- `~/Documents/Finance/USAA/raw/paypal-2026`

_Importance: 3 · Confidence: 1_
