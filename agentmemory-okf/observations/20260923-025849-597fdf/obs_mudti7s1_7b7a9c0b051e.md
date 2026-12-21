---
type: CommandRun
title: Extracted /cb API endpoints from client JS bundle
description: Post-tool terminal scan of /tmp JS bundles for API paths
resource: agentmemory://observation/obs_mudti7s1_7b7a9c0b051e
tags: ["JavaScript bundle analysis", "API endpoint extraction", "regex scanning", "/cb endpoints", "commandrun"]
timestamp: 2026-09-23T08:04:59.228960+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

A terminal Python script used regex to scan four JavaScript bundles in /tmp for API route strings beginning with /cb, /api, /svc, /v1, or /v2. Only client.e3858089cda0dd35946c.js produced matches, revealing seven /cb endpoints related to subscription, purchase, registration verification, and trial data URL flows. The other bundles returned no endpoint matches and the command exited successfully.

## Facts
- Command scanned /tmp/client.e3858089cda0dd35946c.js, /tmp/ps_search.js, /tmp/ps_results.js, and /tmp/ps_vendor.js with a Python regex.
- Regex searched quoted API path strings starting with /cb, /api, /svc, /v1, or /v2, 3-60 chars from [A-Za-z0-9/_-].
- Only client.e3858089cda0dd35946c.js contained matches.
- Matched /cb endpoints: /cb/create-subscription, /cb/generate-triedata-url, /cb/purchase, /cb/purchase-setup-fee, /cb/purchase-timed-access-session, /cb/request-to-purchase, /cb/send-registration-verification-email.
- ps_search.js, ps_results.js, and ps_vendor.js had no endpoint matches; command exit code was 0.

## Concepts
- JavaScript bundle analysis
- API endpoint extraction
- regex scanning
- /cb endpoints

## Files
- `/tmp/client.e3858089cda0dd35946c.js`
- `/tmp/ps_search.js`
- `/tmp/ps_results.js`
- `/tmp/ps_vendor.js`

_Importance: 5 · Confidence: 1_
