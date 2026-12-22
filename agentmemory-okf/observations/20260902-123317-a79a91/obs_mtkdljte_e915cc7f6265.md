---
type: CommandRun
title: web_extract call failed with KeyError: 'results'
description: Attempted TikTok URL extraction via hermes_tools.web_extract
resource: agentmemory://observation/obs_mtkdljte_e915cc7f6265
tags: ["web scraping / web extraction", "KeyError exception handling", "hermes_tools.web_extract API response shape", "commandrun"]
timestamp: 2026-09-02T17:34:21.839534+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 3
confidence: 1
---
# Summary

A Python script attempted to extract content from a TikTok video URL using hermes_tools.web_extract. The call succeeded at the tool level but the returned dictionary lacked the expected 'results' key, causing a KeyError when the script iterated over r["results"]. No content was extracted or printed.

## Facts
- Tool used: execute_code with hermes_tools.web_extract
- Target URL: https://www.tiktok.com/@mohs3njohari/video/7677615492986703122
- char_limit parameter set to 12000
- Error: KeyError: 'results' at line 3 of /private/tmp/hermes_exec_effca673041c/script.py
- Exit code was 0 despite the exception; output captured 190 bytes

## Concepts
- web scraping / web extraction
- KeyError exception handling
- hermes_tools.web_extract API response shape

## Files
- `/private/tmp/hermes_exec_effca673041c/script.py`

_Importance: 3 · Confidence: 1_
