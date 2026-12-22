---
type: CommandRun
title: Python PIL analysis of card-back proof layout metrics
description: Ran in /Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back
resource: agentmemory://observation/obs_mwngvbt7_63e874b40d23
tags: ["PIL image thresholding and bounding-box analysis", "print proof layout QA / typography stroke measurement", "business card artwork verification", "commandrun"]
timestamp: 2026-11-19T11:28:22.405958+00:00
source: agentmemory
session_id: local-68d89dedaa73e303a49f364cef802baa766a2c98d7e9add9c2076b7d28f27555
importance: 5
confidence: 1
---
# Summary

A Python script using PIL analyzed the card-back proof image to verify print layout geometry. It computed ink bounding boxes, margins, column gaps, rule thickness, and thinnest stroke widths across labeled rows and a bottom strip, producing millimeter-precise QA metrics for the business card artwork.

## Facts
- Script thresholded card-back-proof-600dpi.png (grayscale, v>110) at 600 DPI (SC=600/25.4 px/mm)
- ALL INK bbox: x 4.50..84.38, y 8.22..42.51; margins L 4.50 R 4.52 T 8.22 B 8.29 mm on 88.9x50.8 mm card
- Four rows measured (CNC, LASER, EPOXY, MODEL): label x-start ~4.58-4.63, example x-start ~29.07-29.15, column gap 2.93-10.47 mm, right air 1.61-16.39 mm
- STRIP: x 11.78..77.14, width 65.36 mm, symmetric left/right air ~11.77 mm, cap height 1.27 mm
- RULE thickness: 0.212 mm; thinnest strokes: row2 label 0.127 mm, row2 example 0.085 mm, strip 0.042 mm
- Exit code 0; command was auto-approved via a saved 'always' approval for heredoc script execution

## Concepts
- PIL image thresholding and bounding-box analysis
- print proof layout QA / typography stroke measurement
- business card artwork verification

## Files
- `card-back-proof-600dpi.png`

_Importance: 5 · Confidence: 1_
