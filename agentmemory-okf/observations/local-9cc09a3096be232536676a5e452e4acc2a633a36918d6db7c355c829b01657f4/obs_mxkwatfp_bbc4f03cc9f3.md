---
type: file_edit
title: Patched SKILL.md for Carlton Craft front page
description: carltoncrafted-website skill edit
resource: agentmemory://observation/obs_mxkwatfp_bbc4f03cc9f3
tags: ["skill documentation patch", "PHP front page", "RapidWeaver regeneration", "host-conditional content", "category cards", "file_edit"]
timestamp: 2026-12-12T20:56:43.141798+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 5
confidence: 1
---
# Summary

A skill documentation patch added a verified front-page structure section to the carltoncrafted-website SKILL.md. It records that /Volumes/alpha/sites/cc/index.php switches between a hand-written live page and legacy RapidWeaver output based on host, and that edits must stay above the exit. It also notes the current two category cards and the request to add more in the same style.

## Facts
- skill_manage patch to SKILL.md for the carltoncrafted-website skill succeeded with 1 operation applied.
- The patch inserted a section titled Front Page Structure (verified in index.php) before the existing Project Listings (categories on the front page) heading.
- /Volumes/alpha/sites/cc/index.php serves two different pages behind one file: above the exit near the top is a hand-written HTML page with inline CSS, a Things we make grid of category cards, Georgia and Arial fonts, and a paper/accent palette, served only for carltoncrafted.com or www.carltoncrafted.com.
- Below the exit is legacy RapidWeaver output labeled Carlton Creation, served for every other host; live-site edits belong only in the hand-written block above the exit because content below is regenerated on RapidWeaver publish.
- After category-expansion work the front page shows two category cards: Wall art to /designs/ and Signs to /signs/signs.html; the user wants more category cards added in the same style.

## Concepts
- skill documentation patch
- PHP front page
- RapidWeaver regeneration
- host-conditional content
- category cards

## Files
- `SKILL.md`
- `/Volumes/alpha/sites/cc/index.php`

_Importance: 5 · Confidence: 1_
