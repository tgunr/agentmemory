---
type: discovery
title: New Skill Created: faa-tfr-lookup
description: Aviation domain skill for decoding FAA TFRs
resource: agentmemory://observation/obs_mta0761i_3ffd47ff50fe
tags: ["FAA FDC NOTAM", "TFR (Temporary Flight Restriction)", "WFS (Web Feature Service)", "GeoServer", "NOTAM_KEY", "discovery"]
timestamp: 2026-08-26T11:21:34.036464+00:00
source: agentmemory
session_id: 20260826_060429_038cf5
importance: 5
confidence: 1
---
# Summary

A new aviation skill was created to help decode FAA FDC NOTAM / TFR numbers. It provides specific instructions for querying the GeoServer WFS and parsing the resulting JSON metadata, including legal justifications like VIP or Hazards.

## Facts
- Skill name: faa-tfr-lookup
- Category: aviation
- Primary method: Querying FAA TFR GeoServer WFS (GetFeature) using NOTAM_KEY
- NOTAM_KEY format: {year}/{seq}-1-FDC-F
- Avoids Nuxt SPA pages via curl/terminal for data extraction

## Concepts
- FAA FDC NOTAM
- TFR (Temporary Flight Restriction)
- WFS (Web Feature Service)
- GeoServer
- NOTAM_KEY

## Files
- `/Users/davec/.hermes/skills/aviation/faa-tfr-lookup/SKILL.md`

_Importance: 5 · Confidence: 1_
