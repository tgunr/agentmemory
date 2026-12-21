---
type: CommandRun
title: Fetch Radaris person page via curl
description: Retrieved profile HTML for James West in Conroe, TX and grepped for age/Northridge data
resource: agentmemory://observation/obs_mudtjmyq_e33a01530fc8
tags: ["curl HTTP request", "User-Agent spoofing", "web scraping", "grep HTML parsing", "radaris people search", "commandrun"]
timestamp: 2026-09-23T08:06:05.566560+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

A terminal command used curl with a browser-like User-Agent to retrieve a Radaris person search page. The request succeeded with HTTP 200 and 9485 bytes saved to radaris.html, followed by grep attempts to extract age and Northridge-related information from the page content.

## Facts
- Executed curl against https://radaris.com/p/James/West/Conroe-TX/ with custom UA: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) Chrome/126.0.0.0
- Server returned HTTP 200, download size 9485 bytes
- Response body saved to /tmp/radaris.html
- Grep patterns searched for age indicators ('Age:'/'age' followed by 2 digits) and 'Northridge' text in the HTML
- Command exit code 0, no error reported

## Concepts
- curl HTTP request
- User-Agent spoofing
- web scraping
- grep HTML parsing
- radaris people search

## Files
- `/tmp/radaris.html`

_Importance: 4 · Confidence: 1_
