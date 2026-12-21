---
type: CommandRun
title: Probe api.kilo.ai endpoints — 404 on /api/gateway, 307 root, HTML on /v1/models
description: curl diagnostics against live Kilo API host
resource: agentmemory://observation/obs_mwjich3t_87ce4da0cb4f
tags: ["API endpoint discovery", "Vercel deployment", "Next.js app shell", "CSP header inspection", "HTTP status probing", "Kilo API surface", "commandrun"]
timestamp: 2026-11-16T16:58:37.334105+00:00
source: agentmemory
session_id: local-63bd570472d7430dec4c581f71cae3d0df384a8d17f2f6bf3a098d733b1fba30
importance: 5
confidence: 1
---
# Summary

Probed several api.kilo.ai paths to discover the real API surface. All requested API endpoints (/api/gateway, /v1/models) returned HTML Next.js pages with 404 status instead of JSON, and root returns a 307 redirect, indicating the API paths tried are not hosted at those routes. The CSP leaks useful infrastructure details (auth.kilo.ai, cloud-agent-next.kilosessions.ai websockets, Stripe/PostHog/Pylon integrations).

## Facts
- GET https://api.kilo.ai/api/gateway returned HTTP 404, remote ip 64.239.123.193, server: Vercel
- 404 body is a Next.js HTML app shell (data-dpl-id dpl_8hXVsRQqkGkcn693VmYCRW1w3uXJ), not a JSON API error
- Headers include access-control-allow-origin: * and a long CSP allowing login.kilo.ai, auth.kilo.ai, Stripe, PostHog, Pylon, Churnkey, and wss://cloud-agent-next.kilosessions.ai / wss://ingest.kilosessions.ai
- GET https://api.kilo.ai/ returned HTTP 307 (redirect) to /dev/null output
- GET https://api.kilo.ai/v1/models without auth returned an HTML Next.js page (dpl_DzU3yNKJQ4nDoaTbr9YnrKtJTpbh), not JSON models list
- Domain serves a Next.js frontend app on the api subdomain rather than a bare API; requested API paths fall through to the web app 404 page

## Concepts
- API endpoint discovery
- Vercel deployment
- Next.js app shell
- CSP header inspection
- HTTP status probing
- Kilo API surface

## Files
- `/tmp/kilo_gw.html`
- `/tmp/kilo_gw.headers`

_Importance: 5 · Confidence: 1_
