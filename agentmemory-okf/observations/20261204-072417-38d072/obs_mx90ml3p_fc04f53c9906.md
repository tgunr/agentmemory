---
type: CommandRun
title: Fetched and inspected Carlton Creation homepage HTML
description: curl request to carltoncrafted.com returned RapidWeaver/Stacks markup
resource: agentmemory://observation/obs_mx90ml3p_fc04f53c9906
tags: ["curl", "website reconnaissance", "HTML inspection", "RapidWeaver", "Stacks 5", "Foundry 3", "Bootstrap", "commandrun"]
timestamp: 2026-12-04T13:24:36.565487+00:00
source: agentmemory
session_id: 20261204_072417_38d072
importance: 2
confidence: 1
---
# Summary

The agent fetched the Carlton Creation homepage HTML from carltoncrafted.com to inspect its structure. The page is generated with RapidWeaver and Stacks 5.1.1 using Foundry 3 components, with jQuery, Bootstrap, and Font Awesome assets. The command succeeded, but the response was truncated before any HTTP status line was shown.

## Facts
- Ran curl -k -sS -L --max-time 15 against https://carltoncrafted.com/ and truncated output to first 14000 characters via python3.
- Request completed successfully in 251 ms; no error was reported.
- Returned HTML title is "Home | Carlton Creation".
- Page metadata references https://carltoncreation.com/index.php and site name "Carlton Creation".
- HTML generator meta tag is "RapidWeaver".
- Formatter meta tag is "Stacks v5.1.1 (6275)".
- Page includes Foundry 3 Stacks components such as Typeface, Max-Width, Nav Bar Item, Badge, Spacing, Google Font, and Stacks stylesheet.
- Assets include rw_common/themes/FDY/consolidated.css, Stacks CSS, jQuery 2.2.4, Bootstrap bundle, Font Awesome, and files/stacks_page_page4.js.
- The HTTP status line was not visible in the captured, truncated output.

## Concepts
- curl
- website reconnaissance
- HTML inspection
- RapidWeaver
- Stacks 5
- Foundry 3
- Bootstrap

## Files
- `https://carltoncrafted.com/`
- `https://carltoncreation.com/index.php`

_Importance: 2 · Confidence: 1_
