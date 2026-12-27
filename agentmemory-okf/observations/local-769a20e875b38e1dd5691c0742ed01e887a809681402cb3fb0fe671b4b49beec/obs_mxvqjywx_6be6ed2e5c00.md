---
type: CommandRun
title: Extracted GitHub source links from webpage via browser JS
description: browser_exec ran JavaScript to query DOM anchors and filter for github/git URLs
resource: agentmemory://observation/obs_mxvqjywx_6be6ed2e5c00
tags: ["DOM scraping", "GitHub link extraction", "browser automation", "commandrun"]
timestamp: 2026-12-20T11:01:20.383729+00:00
source: agentmemory
session_id: local-769a20e875b38e1dd5691c0742ed01e887a809681402cb3fb0fe671b4b49beec
importance: 3
confidence: 1
---
# Summary

A browser_exec call executed JavaScript to scrape anchor tags from a webpage and filter for source code repository URLs. The result returned 20 GitHub links, predominantly from the openclaw organization, revealing a set of related crawl and agent tooling projects. The call also produced a parameter warning about an invalid timeout argument.

## Facts
- JavaScript used document.querySelectorAll('a') to collect all anchor elements
- Filter matched hrefs containing 'github' or 'git' or 'source'
- 20 links returned, including tw93/Mole and 19 openclaw repositories
- Repositories include agent-skills, discrawl, gitcrawl, slacrawl, notcrawl, telecrawl, graincrawl, crawlkit, crawlbar, acpx, mcporter, Tachikoma, clawpatch, clawbench, Peekaboo, cookbook, plugin-inspector, crabpot
- Warning: 'timeout' parameter is invalid for browser_exec; valid parameters are code, session, timeout_s, local
- Workspace path: /Users/davec/.hermes/profiles/desktop/cache/browser-use/workspace/local-769a20e875b38e1dd5691c0742ed01e887a809681402cb3fb0fe671b4b49beec

## Concepts
- DOM scraping
- GitHub link extraction
- browser automation

## Files
- `/Users/davec/.hermes/profiles/desktop/cache/browser-use/workspace/local-769a20e875b38e1dd5691c0742ed01e887a809681402cb3fb0fe671b4b49beec`

_Importance: 3 · Confidence: 1_
