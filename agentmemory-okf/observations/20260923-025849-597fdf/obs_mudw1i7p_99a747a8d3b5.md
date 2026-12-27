---
type: CommandRun
title: Extracted TDCJ HTML links from local start page
description: Grep filtered CSS, icon, and JavaScript hrefs and limited output to first 30
resource: agentmemory://observation/obs_mudw1i7p_99a747a8d3b5
tags: ["HTML link extraction", "TDCJ website structure", "inmate search", "mailto contacts", "commandrun"]
timestamp: 2026-09-23T09:15:58.452101+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 2
confidence: 1
---
# Summary

The command enumerated unique hyperlinks in a saved TDCJ start HTML file, excluding stylesheet, icon, and script assets. The results map key navigation and service destinations, especially inmate search and offender email contacts, which are useful for understanding or scraping the site structure.

## Facts
- Command exited with code 0 after sorting unique href matches and keeping the first 30.
- The output contained 24 unique entries, including a placeholder href="#" and links to gov.texas.gov, ITD TDCJ Intranet, TCI, and the main www.tdcj.texas.gov site.
- TDCJ pages included /directory/index.html, /index.html, /ks_career.html, /ks_facility.html, /ks_offender.html, /ks_victim.html, /kss_how.html, /kss_inside.html, /kss_news.html, /kss_online.html, and /offender_info/email.html.
- Service links included https://inmate.tdcj.texas.gov/InmateSearch/ and https://get.adobe.com/reader/.
- Other links included texas.gov, veterans.portal.texas.gov, tsl.texas.gov/trail/index.html, and mailto:classify@tdcj.texas.gov / mailto:webadmin@tdcj.texas.gov.

## Concepts
- HTML link extraction
- TDCJ website structure
- inmate search
- mailto contacts

## Files
- `/tmp/tdcj_start.html`

_Importance: 2 · Confidence: 1_
