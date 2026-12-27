---
type: CommandRun
title: Extracted links and assets from saved Potter portal HTML
description: Parsed /tmp/potter_portal.html for href/action URLs and script src attributes
resource: agentmemory://observation/obs_mudw2uir_cf4aafaa77b7
tags: ["HTML scraping", "endpoint enumeration", "TylerUI", "ASP.NET portal", "commandrun"]
timestamp: 2026-09-23T09:17:01.054809+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 3
confidence: 1
---
# Summary

The command parsed the saved Potter portal HTML and listed its links, forms, and script assets. It revealed Tyler portal navigation endpoints, dashboard IDs, an external payment page, and bundled frontend resources.

## Facts
- Command ran in /tmp against /tmp/potter_portal.html
- Portal routes include /Portal/, /Portal/Account/Register, /Portal/Account/Login, /Portal/Home/Dashboard/29, and /Portal/Home/Dashboard/26
- External payment link is https://www.co.potter.tx.us/page/potter.Make.Payments
- JavaScript bundles include /Portal/bundles/ModernizrDefunctr and /Portal/bundles/TylerUiJs
- Portal scripts include /Portal/Scripts/ePortal/main.js and /Portal/Scripts/ePortal/ePortal.js
- Styles and assets include TylerUI CSS, Kendo CSS, main.css, print.css, and favicon/apple-touch icons

## Concepts
- HTML scraping
- endpoint enumeration
- TylerUI
- ASP.NET portal

## Files
- `/tmp/potter_portal.html`

_Importance: 3 · Confidence: 1_
