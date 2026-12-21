---
type: CommandRun
title: Fetched Texas SOS and Comptroller pages for business registration info
description: curl loop over four URLs with inline Python HTML-to-text extraction
resource: agentmemory://observation/obs_mwp0k4zo_1a1127d1243d
tags: ["web scraping", "curl", "HTML to text extraction", "Texas business registration", "assumed name certificate", "sales and use tax", "franchise tax", "PDF detection", "commandrun"]
timestamp: 2026-11-20T13:27:18.836235+00:00
source: agentmemory
session_id: local-c927ce85e6173b0781f75eb5f7fd815b1ba2f862766f1e085582602b70aa817a
importance: 4
confidence: 1
---
# Summary

A research command fetched Texas Secretary of State and Comptroller pages to gather business registration and tax requirements. The assumed-name HTML page was not found, but the associated PDF form 503 downloaded fine (808 KB). The sales tax page content began but was truncated, so franchise tax results and full page content remain unconfirmed.

## Facts
- Command looped over four URLs: sos.state.tx.us/corp/assumedname.shtml, sos.state.tx.us/corp/forms/503_boc.pdf, comptroller.texas.gov/taxes/sales/, comptroller.texas.gov/taxes/franchise/
- The assumedname.shtml URL returned a "requested file was not found" error page, so the assumed name page URL is invalid or moved
- The PDF form 503_boc.pdf downloaded successfully at 808652 bytes (assumed name certificate form)
- Inline Python strips script/style tags, removes HTML tags, unescapes entities, and prints the first 3500 chars
- Sales tax page content was truncated in the output
- Secretary of State site displayed many outdated banner notices (weather closures, outages)

## Concepts
- web scraping
- curl
- HTML to text extraction
- Texas business registration
- assumed name certificate
- sales and use tax
- franchise tax
- PDF detection

## Files
- `/tmp/page.html`

_Importance: 4 · Confidence: 1_
