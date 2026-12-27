---
type: CommandRun
title: Diagnosed html_extract main-content parsing on fixture
description: Diagnostic parser trace in kanban workspace t_a432cdc0
resource: agentmemory://observation/obs_mxw29a4a_bfaa9bad0248
tags: ["HTML parsing", "main content extraction", "_ReadableParser", "skip/main/body depth tracking", "opportunity_scanner", "commandrun"]
timestamp: 2026-12-20T16:28:57.082547+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 6
confidence: 1
---
# Summary

A diagnostic harness subclassed opportunity_scanner.html_extract._ReadableParser and streamed the fixture while recording skip, main, and body depths. The trace showed the main/article content being tracked at main depths 2 and 3, but finish() produced an empty main parts list, indicating extraction did not include that content.

## Facts
- Ran from /home/davec/.hermes/kanban/workspaces/t_a432cdc0 using opportunity_scanner.html_extract.
- Subclassed H._ReadableParser to print data with skip, main, and body depth values and the current stack while parsing tests/fixtures/page.html as https://shop.example/notes.
- Navigation items Home, About, Login, CNC, and Laser appeared with skip=1, main=0, body=1 under body/header/nav/a.
- Article text Kerk compensation explained and Summary of the kerf article. appeared with skip=1, main=2, body=1 under main/article/h2/a and body/main/article/p.
- Sidebar text Cut list automation for cabinet shops appeared with skip=1, main=3, body=1 under html/body/main/a, while Buy our laser filament appeared with skip=2, main=3, body=1 under html/body/aside/a.
- Footer text Privacy and Read more appeared with skip=3, main=3, body=1 under html/body/footer/a.
- finish() returned an empty main parts list despite nested main/article content being tracked at main depths 2 and 3.

## Concepts
- HTML parsing
- main content extraction
- _ReadableParser
- skip/main/body depth tracking
- opportunity_scanner

## Files
- `/home/davec/.hermes/kanban/workspaces/t_a432cdc0/tests/fixtures/page.html`

_Importance: 6 · Confidence: 1_
