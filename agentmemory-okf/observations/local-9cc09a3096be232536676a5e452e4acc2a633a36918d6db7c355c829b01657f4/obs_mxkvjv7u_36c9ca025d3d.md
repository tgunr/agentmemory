---
type: WebFetch
title: Inspect xTool projects page filter controls and scripts
description: Browser execution on xTool store projects listing
resource: agentmemory://observation/obs_mxkvjv7u_36c9ca025d3d
tags: ["xTool projects page", "filter controls", "web scraping", "webfetch"]
timestamp: 2026-12-12T20:35:45.738621+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 2
confidence: 1
---
# Summary

Inspected the xTool store projects page to understand available filter controls and any API endpoints. The page renders a rich filter UI covering machines, categories, materials, file types, and licenses, but the script/API portion of the output was truncated, so endpoint discovery remains incomplete.

## Facts
- Browser exec queried document for elements matching P3/O1/xTool/Machines text and script srcs
- Page exposes project filter dimensions: Machines, Categories, Highlights (Atomm Featured, Customizable, With Instruction, Multi Color), Content Type (Premium/Free/Parametric Templates/Exclusive), Materials (Wood, Metal, Acrylic, Glass, Leather, Paper, Vinyl, Fabric & Felt), Included Files (XCS, SVG, PNG, JPG, DXF, STL), Licenses (Public Domain, BY, BY-SA, BY-ND, BY-NC, BY-NC-SA, BY-NC-ND, Standard)
- Category tree includes Home Decor, Holidays & Occasions, Toys/Games/Models, Pet, Office & Tech, Jewelry & Accessories, Kitchen, Outdoor & Garden, Crystal & Color, Apparel, Other
- Output was truncated before script src list was fully shown

## Concepts
- xTool projects page
- filter controls
- web scraping

_Importance: 2 · Confidence: 1_
