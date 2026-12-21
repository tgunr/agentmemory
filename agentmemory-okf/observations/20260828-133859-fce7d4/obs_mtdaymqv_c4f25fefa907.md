---
type: CommandRun
title: Browser script failed: missing agent_helpers module
description: Attempt to read epoxy.com tabletop resin pricing and viscosity data via browser automation
resource: agentmemory://observation/obs_mtdaymqv_c4f25fefa907
tags: ["browser automation", "Python", "web scraping", "browser-use", "ModuleNotFoundError", "epoxy.com", "commandrun"]
timestamp: 2026-08-28T18:46:10.085229+00:00
source: agentmemory
session_id: 20260828_133859_fce7d4
importance: 2
confidence: 1
---
# Summary

A browser_exec script attempted to open the epoxy.com tabletop resin page and extract price and viscosity using browser-use helper functions. It aborted before loading or reading page content because agent_helpers was not available in the browser-use environment. The planned price/viscosity research therefore needs an available helper module or an alternative browser automation approach.

## Facts
- Browser execution targeted https://www.epoxy.com/epoxy-tabletop-resin.aspx to inspect live pricing and viscosity.
- The script imported new_tab, page_info, js, and wait_for_load from agent_helpers and used JavaScript to collect price-like text and a 950-related viscosity match.
- Execution failed with exit_code 1 and stderr: ModuleNotFoundError: No module named 'agent_helpers'; no page data was printed.
- stderr also showed a SyntaxWarning for an invalid escape sequence '\$' at line 6 before the import error.

## Concepts
- browser automation
- Python
- web scraping
- browser-use
- ModuleNotFoundError
- epoxy.com

_Importance: 2 · Confidence: 1_
