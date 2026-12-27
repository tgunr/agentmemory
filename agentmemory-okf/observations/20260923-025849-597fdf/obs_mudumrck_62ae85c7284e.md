---
type: CommandRun
title: Listed ody_*.html files in /tmp with sizes
description: Routine directory listing of scraped HTML artifacts
resource: agentmemory://observation/obs_mudumrck_62ae85c7284e
tags: ["HTML scraping artifacts", "directory listing", "commandrun"]
timestamp: 2026-09-23T08:36:30.835326+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 2
confidence: 1
---
# Summary

A terminal listing enumerated all ody_*.html files in /tmp along with their byte sizes. The results show a mix of small result pages (ody_res*.html, ~300-450 bytes) and large scraped case/source pages (ody_s*.html, ody_case*.html, ody_u*.html, ~7k-160k bytes). No further action was taken.

## Facts
- Command ran in /tmp: ls -la ody_*.html | awk '{print $5, $9}'
- Exit code 0; no errors
- 32 matching files found, sizes ranging from 339 bytes (ody_res12.html) to 160168 bytes (ody_s900.html)
- Largest files include ody_s100b.html (158204), ody_s200.html (157954), ody_us100.html (157996), ody_s900.html (160168)

## Concepts
- HTML scraping artifacts
- directory listing

## Files
- `/tmp/ody_case.html`
- `/tmp/ody_case2.html`
- `/tmp/ody_case3.html`
- `/tmp/ody_def2.html`
- `/tmp/ody_idx.html`
- `/tmp/ody_res.html`
- `/tmp/ody_res2.html`
- `/tmp/ody_res3.html`
- `/tmp/ody_res4.html`
- `/tmp/ody_res5.html`
- `/tmp/ody_res6.html`
- `/tmp/ody_res7.html`
- `/tmp/ody_res8.html`
- `/tmp/ody_res9.html`
- `/tmp/ody_res10.html`
- `/tmp/ody_res11.html`
- `/tmp/ody_res12.html`
- `/tmp/ody_res13.html`
- `/tmp/ody_res200.html`
- `/tmp/ody_res201.html`
- `/tmp/ody_res202.html`
- `/tmp/ody_res203.html`
- `/tmp/ody_res204.html`
- `/tmp/ody_res205.html`
- `/tmp/ody_res206.html`
- `/tmp/ody_res900.html`
- `/tmp/ody_s100.html`
- `/tmp/ody_s100b.html`
- `/tmp/ody_s200.html`
- `/tmp/ody_s900.html`
- `/tmp/ody_u2.html`
- `/tmp/ody_ures1.html`
- `/tmp/ody_us100.html`
- `/tmp/ody_us100b.html`

_Importance: 2 · Confidence: 1_
