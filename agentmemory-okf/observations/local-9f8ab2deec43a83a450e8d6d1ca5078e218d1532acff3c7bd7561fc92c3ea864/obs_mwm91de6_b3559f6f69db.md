---
type: CommandRun
title: Scraped Craigslist listing links via browser JS
description: Enumerated anchor hrefs/innerText from a Craigslist search results page
resource: agentmemory://observation/obs_mwm91de6_b3559f6f69db
tags: ["browser automation", "DOM querying with JavaScript", "web scraping", "Craigslist search results", "RTX 3090 GPU listings", "price extraction", "commandrun"]
timestamp: 2026-11-18T15:01:21.288356+00:00
source: agentmemory
session_id: local-9f8ab2deec43a83a450e8d6d1ca5078e218d1532acff3c7bd7561fc92c3ea864
importance: 5
confidence: 1
---
# Summary

The agent used a browser_exec hook to run JavaScript against a Craigslist search results page, counting 59 anchors and extracting href/innerText pairs matching craigslist.org/view or containing "$". The ten matched listings are GPU/hardware posts (RTX 3090s, a Dell ultrawide monitor, and server-buying ads) across Chicago, Downers Grove, Waukesha, Madison, and Detroit. This provides the listing URLs needed for the next step of scraping individual listing pages for prices/details, though prices were not present in this result-level text.

## Facts
- browser_exec ran in-page JS: counted anchors with document.querySelectorAll("a").length, then mapped a.href + " | " + a.innerText.trim() and filtered for includes("craigslist.org/view") or includes("$"), sliced to 20, joined by newline
- Page contained 59 total anchors
- Filtered results yielded 10 craigslist.org/view listing URLs (each URL appeared twice, once from an image/blank anchor and once with title text)
- Listings are computer-parts related: "Selling my MOBO, RAM, CPU, PSU, & GPU" (chicago), "EVGA RTX 3090 FTW3 ULTRA - USED" (chicago), "WE BUY COMPUTER SERVERS FROM DELL, SUPERMICRO, HP, HPE, CISCO & MORE" (3 duplicate posts, chicago), "WE BUY USED/NEW NVIDIA & OTHER GPUS/GRAPHICS, VIDEO CARDS. SERVERS &" (chicago, detroit), "Nvidia GeForce RTX 3090 Ventus 3x 24g OC" (downers-grove), "Dell 34” Ultra wide QHD Gaming Monitor" (waukesha), "EVGA RTX 3090 FTW" (madison)
- No "$" price substrings appeared in the extracted innerText — listing titles alone were captured, no prices visible from this selector
- Listing IDs observed include c2fKMuP3sRK7vdhfTgygED, 1MmNqN3AkCjfzkPUrKrmkc, uRpjfwEYscxeEJ4cbwaKmj, toEPc8D2WeJ3AztZN5HQXX, 9AsxJN4j55uLYNbCtDmGLJ, mQ26YrP8QwBTkvrxApV7bt
- Workspace: /Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_2e34b0a2d7b34e1e9b8766ded457e599

## Concepts
- browser automation
- DOM querying with JavaScript
- web scraping
- Craigslist search results
- RTX 3090 GPU listings
- price extraction

_Importance: 5 · Confidence: 1_
