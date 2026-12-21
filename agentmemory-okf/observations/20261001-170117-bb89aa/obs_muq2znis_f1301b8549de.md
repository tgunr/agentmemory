---
type: CommandRun
title: iTunes lookup of 5 app IDs returned only 2 results, no Mac device support
description: Querying App Store ratings and supportedDevices for candidate app IDs
resource: agentmemory://observation/obs_muq2znis_f1301b8549de
tags: ["iTunes Search API lookup", "App Store metadata", "supportedDevices Mac detection", "app compatibility research", "curl JSON fetch", "commandrun"]
timestamp: 2026-10-01T22:03:43.439022+00:00
source: agentmemory
session_id: 20261001_170117_bb89aa
importance: 4
confidence: 1
---
# Summary

A curl+python script queried the iTunes lookup API for five app IDs to check macOS desktop support and ratings. Only two IDs resolved: NFC.cool Tools Tag Reader (no Mac devices, ~4.48 rating from 6771 ratings) and an audio track named "Pray (Live at Lifeside Studios)" that is clearly not a software app. The other three IDs returned nothing, suggesting invalid IDs, non-US store availability, or an entity=software mismatch — the IDs may need verification before reuse.

## Facts
- Command: cd /tmp && curl -s "https://itunes.apple.com/lookup?id=1252827682,1249686798,6446508354,482107544,1557091624&country=us&entity=software" -o lk.json, then a python3 one-liner parses results
- Only 2 of the 5 IDs returned results; 3 IDs produced no output
- Result 1: "NFC.cool Tools Tag Reader" — supportedDevices count 130, no Mac/Apple Silicon devices, averageUserRating 4.48427, userRatingCount 6771
- Result 2: "Pray (Live at Lifeside Studios)" — 0 supported devices, rating None, rating count None (looks like a music track, not a software app)
- Script filters supportedDevices for names containing "Mac" or "Apple Silicon" to detect macOS compatibility
- The python print reused the variable name n for both supportedDevices length and userRatingCount, so output "n=130 ... n=6771" is ambiguous

## Concepts
- iTunes Search API lookup
- App Store metadata
- supportedDevices Mac detection
- app compatibility research
- curl JSON fetch

## Files
- `/tmp/lk.json`

_Importance: 4 · Confidence: 1_
