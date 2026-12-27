---
type: CommandRun
title: Extracted external URLs from randall_jail.html
description: Python regex scan of src/href attributes, excluding CDN domains
resource: agentmemory://observation/obs_mudw6mx6_4d37e99be2c2
tags: ["HTML link extraction", "external dependency enumeration", "web reconnaissance", "commandrun"]
timestamp: 2026-09-23T09:19:57.831443+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

A Python script scanned /tmp/randall_jail.html for all external src and href URLs, filtering out common CDN domains. The output reveals a list of third-party references including Randall County government resources, myocv.com assets and PDFs, law enforcement sites, and mapping services, useful for understanding external dependencies and data leakage surface.

## Facts
- Command: python3 script reading /tmp/randall_jail.html with utf-8 encoding, errors ignored
- Regex pattern: (?:src|href)="(https?://[^"]+)" against HTML source
- Excluded domains: googleapis, gstatic, w3.org
- Exit code: 0, no errors
- Extracted URLs include: myocv.com S3 assets, randallLogo.png, randall-icon.png, Complaint Form PDF, Naloxone pamphlet, SAAPI Policy PDF
- Other extracted domains: randallcounty.gov, amapolice.org, comparitech.com, ncic.com, rcsotraining.elementlms.com, reportit.leadsonline.com, vinelink.com, thesheriffapp.com, apps.myocv.com/share/a59379118
- Google Maps and Google Tag Manager URLs also present

## Concepts
- HTML link extraction
- external dependency enumeration
- web reconnaissance

## Files
- `/tmp/randall_jail.html`

_Importance: 4 · Confidence: 1_
