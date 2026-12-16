---
type: CommandRun
title: Visual Regression Sweep: Landing and Floral Pages
description: Automated UI testing across multiple breakpoints
resource: agentmemory://observation/obs_mxopc1by_6a1956e29816
tags: ["visual regression testing", "luminosity check", "responsive design testing", "UI automation", "commandrun"]
timestamp: 2026-12-15T12:52:47.422206+00:00
source: agentmemory
session_id: local-80a44513d0079339733563bf12a12be5ee1a4d78c2a530bc505a694485c505d5
importance: 5
confidence: 1
---
# Summary

Ran a batch visual regression test using a custom boot script to check design fidelity on the landing and Floral category pages. The results indicate several luminosity failures where design elements (ground and rings) are not sufficiently black, particularly on the Floral category.

## Facts
- Tested widths: 375, 768, 1440
- Landing page (375px): 13 pass, 2 fail (issues: ground not black, border ring not black)
- Floral page (375px): 13 pass, 7 fail (issues: border ring and ground luminosity errors)
- Common failure mode: "ground not black" and "border ring not black" luminosity checks
- Broken image detected in both categories

## Concepts
- visual regression testing
- luminosity check
- responsive design testing
- UI automation

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_aa4dba71/screenshots/landing-375.jpg`

_Importance: 5 · Confidence: 1_
