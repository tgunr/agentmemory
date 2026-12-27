---
type: CommandRun
title: browser_exec: live inlay preview regression test on carltoncrafted.com
description: Session carlton-stage-regression, verified black-on-colored inlay views across solid/random/gold grid styles
resource: agentmemory://observation/obs_mx9cadfe_d819b7e59b8c
tags: ["browser automation", "CDP", "canvas pixel analysis", "inlay preview", "regression testing", "commandrun"]
timestamp: 2026-12-04T18:51:02.138746+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

A browser automation script ran a regression test on carltoncrafted.com's floral designs, opening a design dialog and switching between solid, random, and gold inlay preview styles while analyzing canvas pixel data. All three modes returned expected statuses with no JavaScript errors, confirming the black-over-colored inlay preview behavior works as designed across grid style variations.

## Facts
- Tool: browser_exec, duration 25844ms, status ok, no errors
- Navigated to https://carltoncrafted.com/designs/?cat=Floral and clicked a design
- Solid grid: status 'Approximate inlay preview', 164535 red pixels, 95604 black pixels, modalMatches true
- Random grid: 164535 selected pixels, all 164535 colored, 1 unique color, modalMatches true
- Gold grid: unchanged true, status 'Gold preview', no errors
- Note text: 'Inlay previews are approximate: the design stays black over the detected colored inlays. Some open or ambiguous designs remain original.'

## Concepts
- browser automation
- CDP
- canvas pixel analysis
- inlay preview
- regression testing

## Files
- `/Users/davec/.hermes/cache/browser-use/workspace/local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce`

_Importance: 5 · Confidence: 1_
