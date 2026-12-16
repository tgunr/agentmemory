---
type: discovery
title: Inspect Next.js payload and external scripts
description: Analyzing HTML structure and __next_f chunks for site architecture
resource: agentmemory://observation/obs_mupnokwm_723516ede286
tags: ["Next.js streaming", "__next_f payloads", "React Server Components", "Client-side tracking", "discovery"]
timestamp: 2026-10-01T14:55:12.593632+00:00
source: agentmemory
session_id: 20260929_071815_cfed8c
importance: 4
confidence: 1
---
# Summary

The code executed a web request to inspect the target page's structure. It identified the presence of Next.js server components via the __next_f streaming protocol and clarified that 'groupby' is an external tracking script rather than an internal API pattern.

## Facts
- The site uses Next.js as evidenced by 'self.__next_f.push' payloads.
- Detected 73 '__next_f' chunks in the HTML body.
- The 'groupby' keyword refers to an external script: 'https://cdn.groupbycloud.com/gb-tracker-client-5.min.js'.
- Next.js flight data contains component identifiers like 'OutletBoundary' and 'AsyncMetadataOutlet'.

## Concepts
- Next.js streaming
- __next_f payloads
- React Server Components
- Client-side tracking

## Files
- `https://www.shopmyexchange.com/browse?query=easy+chair&pageNo=165`

_Importance: 4 · Confidence: 1_
