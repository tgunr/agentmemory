---
type: CommandRun
title: Discovered ASP.NET hidden form fields in HTML
description: grep and Python analysis of /tmp/ody_s100b.html
resource: agentmemory://observation/obs_mudtnss0_fbb703f29819
tags: ["HTML form analysis", "ASP.NET WebForms hidden fields", "web scraping reconnaissance", "commandrun"]
timestamp: 2026-09-23T08:09:19.724026+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

A terminal command searched /tmp/ody_s100b.html for specific form field names and listed all hidden inputs. The page contains several empty-value hidden inputs (SearchType, SearchMode, NameTypeKy, StatusType, ShowInactive) but no SearchType select element, indicating these fields are likely populated via JavaScript or postback. Standard ASP.NET WebForms viewstate and validation tokens are also present.

## Facts
- Hidden inputs found: SearchType, SearchMode, NameTypeKy, StatusType, ShowInactive — all with empty values
- No <select> element with id or name SearchType exists in the page
- ASP.NET WebForms fields present: __EVENTTARGET, __EVENTARGUMENT, __VIEWSTATE, __VIEWSTATEGENERATOR, __EVENTVALIDATION
- Custom hidden inputs: NodeID="100,105,110,120,130,140,150,160,180", NodeDesc="All County Courts"

## Concepts
- HTML form analysis
- ASP.NET WebForms hidden fields
- web scraping reconnaissance

## Files
- `/tmp/ody_s100b.html`

_Importance: 4 · Confidence: 1_
