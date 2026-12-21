---
type: CommandRun
title: GPU price monitor script runs successfully via bash subprocess
description: Ran gpu_price_monitor.sh with /bin/bash, cwd=/tmp; exit code 0, no stderr
resource: agentmemory://observation/obs_mvmgzrpg_933b44ee8972
tags: ["GPU price monitoring", "cron scheduled script", "subprocess subprocess.run shell=False", "browser_exec", "web scraping aggregation", "Craigslist listing parsing", "eBay search URL construction", "GPU 价格监控", "commandrun"]
timestamp: 2026-10-24T14:04:21.119371+00:00
source: agentmemory
session_id: local-7762db6b731d3fa65e453ad2982e8cfc1a9ccefb688b2780d35974c5f87ca38b
importance: 4
confidence: 1
---
# Summary

The cron-triggered GPU price monitoring script was invoked through a Python subprocess with /bin/bash as an explicit interpreter and working directory /tmp, completing successfully with exit code 0 and no errors. It produced a full price report aggregating retail, used-market averages, and live Chicago Craigslist listings for RTX 3090/4080/4090, Tesla P40, and RTX A4000 GPUs. Craigslist offers ($550–$650 for RTX 3090) are notably below the aggregated used-market averages, which is useful for sourcing decisions.

## Facts
- Executed via Python subprocess.run(['/bin/bash', '/Users/davec/.hermes/profiles/ollama/scripts/gpu_price_monitor.sh'], cwd='/tmp') inside browser_exec
- Exit code 0; stderr empty; report generated for 2026-10-24 09:03 CDT
- GPUDojo: rtx-3090 used from $1,399 / new from $1,800; rtx-4090 used from $3,800 / new from $2,073; rtx-4080-super used from $1,200 / new from $1,430; tesla-p40 used from $345 / new from $420; a4000 used from $949 / new from $1,045
- SecondHandSilicon averages: nvidia-rtx-3090 $1308; nvidia-rtx-4080-super $1259; nvidia-rtx-4090 $3067; tesla-p40 $288; rtx-a4000 $957
- TheComparator cheapest new offers: rtx-3090 $2,399; rtx-4090 $4,499; rtx-4080-super $1,745
- Craigslist (chicago) live listings: RTX 3090 Ventus 3x 24g OC $650 (south chicagoland); Nvidia MSI RTX 3090 $550 (south chicagoland); Razer Blade 16 w/ RTX 4080 laptop $1,875 (Logan Square)
- No parseable Craigslist listings for tesla p40 or rtx a4000
- Report includes eBay used-search links for rtx 3090 24gb, rtx 4080 super, tesla p40 24gb, rtx a4000 (sold items, sorted by lowest price first)
- Sources listed: gpudojo.com, secondhandsilicon.com, thecomparator.tech, craigslist.org, ebay.com

## Concepts
- GPU price monitoring
- cron scheduled script
- subprocess subprocess.run shell=False
- browser_exec
- web scraping aggregation
- Craigslist listing parsing
- eBay search URL construction
- GPU 价格监控

## Files
- `/Users/davec/.hermes/profiles/ollama/scripts/gpu_price_monitor.sh`

_Importance: 4 · Confidence: 1_
