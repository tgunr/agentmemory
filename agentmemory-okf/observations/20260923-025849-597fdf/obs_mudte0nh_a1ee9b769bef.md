---
type: CommandRun
title: Fetched TDCJ inmate search page and extracted form fields
description: curl request to inmate.tdcj.texas.gov InmateSearch start action
resource: agentmemory://observation/obs_mudte0nh_a1ee9b769bef
tags: ["HTML form parsing", "curl HTTP request", "TDCJ inmate search", "commandrun"]
timestamp: 2026-09-23T08:01:43.369376+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

Downloaded the Texas DCJ inmate search start page using curl with a browser user agent and parsed its HTML structure. The page exposes a search form with fields for last name, first name, TDCJ number, SID, plus gender and race dropdowns. This reveals the endpoint's input contract for querying inmate records.

## Facts
- HTTP 200 response, 14865 bytes downloaded from https://inmate.tdcj.texas.gov/InmateSearch/start.action
- HTML saved to /tmp/tdcj_start.html
- Form inputs found: hidden page=index, lastName (size 15), firstName (size 15), tdcj (maxlength 8), sid (maxlength 8), submit btnSearch
- Select elements found: gender, race
- First grep for <form tags failed with "maximum repetition exceeds 255" regex error

## Concepts
- HTML form parsing
- curl HTTP request
- TDCJ inmate search

## Files
- `/tmp/tdcj_start.html`

_Importance: 5 · Confidence: 1_
