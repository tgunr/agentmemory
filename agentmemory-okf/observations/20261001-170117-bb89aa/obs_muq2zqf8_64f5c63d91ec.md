---
type: CommandRun
title: iTunes Search API query for NFC Mac software (US)
description: Fetched and listed 19 macSoftware results with ratings for term "NFC" in the US store
resource: agentmemory://observation/obs_muq2zqf8_64f5c63d91ec
tags: ["iTunes Search API", "macSoftware entity query", "NFC Mac apps", "market research", "app rating data", "curl API request", "commandrun"]
timestamp: 2026-10-01T22:03:47.200985+00:00
source: agentmemory
session_id: 20261001_170117_bb89aa
importance: 3
confidence: 1
---
# Summary

A terminal command queried the iTunes Search API for Mac software matching "NFC" in the US store and parsed the results into a rating-ranked listing. The results show a sparse competitive landscape: the few NFC-focused Mac apps have essentially zero ratings, while the highest-engagement results are adjacent utilities (Amiibox, AusweisApp). This is useful market-sizing evidence for a Mac NFC utility project.

## Facts
- Queried https://itunes.apple.com/search with term=NFC, country=us, entity=macSoftware, limit=20
- Raw JSON saved to /tmp/mac.json; parsed with inline python3 to print rating, rating count, and name
- resultCount = 19
- Top by rating count: Amiibox - Identify & Write NFC (4.66, 1894 ratings)
- Second by rating count: AusweisApp Bund (4.24, 1043 ratings)
- Other rated apps: Phone Doctor - Device Data Hub (4.31, 764), QR Code Reader (4.74, 126), Link HUB Lock Screen Widgets (4.37, 19)
- Several NFC-titled apps have 0 ratings: NFC Tools for Desktop, Nfc Ideas, NFC Tools KBC, NFC Utils, Tag and Tell, Desktop Reader
- Some results are irrelevant to NFC (NHS3100 Temperature Logger, Filament-Tracker, Card Sense Trainer for Omaha, ID Vault)
- Exit code 0, no errors

## Concepts
- iTunes Search API
- macSoftware entity query
- NFC Mac apps
- market research
- app rating data
- curl API request

## Files
- `/tmp/mac.json`

_Importance: 3 · Confidence: 1_
