---
type: FileRead
title: Read /tmp/ody.html lines 61-112
description: County Clerk Odyssey Public Access HTML/JavaScript excerpt
resource: agentmemory://observation/obs_mudtkv5g_ea9690faeb6c
tags: ["JavaScript DOM manipulation", "XMLHttpRequest ActiveXObject AJAX fallback", "Odyssey Public Access county clerk system", "fileread"]
timestamp: 2026-09-23T08:07:02.831412+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 3
confidence: 1
---
# Summary

Read a section of /tmp/ody.html containing JavaScript for location/combo box management and the start of the HTML body for a County Clerk Court Records Inquiry page. The code shows legacy AJAX patterns (ActiveXObject/XMLHttpRequest) and DOM display toggling for location options, relevant to understanding the Odyssey Public Access system frontend.

## Facts
- File read: /tmp/ody.html, offset 61, limit 58
- JavaScript functions UpdateSearchCombo and include manipulate sbxControlID2 select element
- include() uses ActiveXObject for IE and XMLHttpRequest fallback for other browsers
- Page header: County Clerk - Court Records Inquiry, Montgomery County Odyssey Public Access
- HTML references mctx.org help link and mont_county_grey.bmp image
- Body onload calls LocationChange(); navigation includes Logout and My Account links

## Concepts
- JavaScript DOM manipulation
- XMLHttpRequest ActiveXObject AJAX fallback
- Odyssey Public Access county clerk system

## Files
- `/tmp/ody.html`

_Importance: 3 · Confidence: 1_
