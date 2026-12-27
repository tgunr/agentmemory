---
type: FileRead
title: HomemadeTools.net scraping reference notes loaded
description: skill_view for web-scraping skill read references/homemadetools.md (session notes dated 2026-08-19)
resource: agentmemory://observation/obs_mxkwae8r_488a11a810a5
tags: ["web scraping", "Cloudflare JS challenge", "AMember authentication", "site taxonomy / category slugs", "plan page structured data", "fileread"]
timestamp: 2026-12-12T20:56:23.451809+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 6
confidence: 1
---
# Summary

A skill_view call loaded the web-scraping reference notes for HomemadeTools.net, capturing the site's AMember login flow, Cloudflare bot protection, 117-category taxonomy, and per-plan page schema. These notes are essential for building a reliable scraper that can enumerate plans across categories without triggering bot protection.

## Facts
- Site: https://homemadetools.net; member auth via AMember at /amember/login with fields amember_login and amember_pass, submit button input[type=submit] value "Login" inside #am-login-form; member area includes Forum, Tool Plans, Build Feeds, Tool eBooks, Categories, Best Tools, New.
- Site is protected by Cloudflare, which blocks direct curl; a real browser passes the JS challenge, so scraping must use a browser-like client.
- 117 categories exist at /plansCategories; per-category views at /plansCategories/view?slug=<slug>, with plan counts rendered as "Category Name (N)".
- Top categories by plan count: Lathe Accessories 420, Machining 204, Jigs 164, Forging and Casting 120, Vises 120, Milling 101, Measuring and Marking 99, Drilling and Drill Presses 91, Sharpening 86, Hunting and Fishing 84, Welding 59, Hammers 57, Tool Holders 51, Wood Lathes 51, Electrical 10.
- Category slugs include lathe-accessories, machining, milling, welding, woodworking, jigs, vises, cnc, metalworking, knife-making, with 117 total; the full slug list is stored in the reference file.
- Plan detail pages live at /homemade-<name> (e.g. /homemade-dividing-guide) and expose fields: TOOL, PLANS (File #1), BUILDER (e.g. bruce.desertrat on homemadetools.net), DESCRIPTION, RATING, CATEGORIES, TAGS, LEVEL OF DETAIL (1-5), and URL pointing to the forum post.

## Concepts
- web scraping
- Cloudflare JS challenge
- AMember authentication
- site taxonomy / category slugs
- plan page structured data

## Files
- `references/homemadetools.md`

_Importance: 6 · Confidence: 1_
