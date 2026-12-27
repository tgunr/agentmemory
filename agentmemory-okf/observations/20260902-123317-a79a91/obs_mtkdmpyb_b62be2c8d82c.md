---
type: CommandRun
title: TikTok page HTML fetched and parsed for video metadata
description: curl with browser headers saved page to /tmp/tt/page.html, then Python extracted __UNIVERSAL_DATA_FOR_REHYDRATION__ JSON
resource: agentmemory://observation/obs_mtkdmpyb_b62be2c8d82c
tags: ["web scraping", "HTML parsing", "JSON extraction", "__UNIVERSAL_DATA_FOR_REHYDRATION__", "TikTok itemStruct", "commandrun"]
timestamp: 2026-09-02T17:35:16.447441+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 5
confidence: 1
---
# Summary

A shell command used curl with browser-like headers to download a TikTok video page, then a Python snippet located the __UNIVERSAL_DATA_FOR_REHYDRATION__ JSON blob, recursively searched for itemStruct, and printed video metadata including author, description, region, music, and creation time. This demonstrates scraping TikTok's embedded rehydration data for content extraction.

## Facts
- Fetched https://www.tiktok.com/@mohs3njohari/video/7677615492986703122 via curl with Chrome/126 user-agent headers
- HTML saved to /tmp/tt/page.html, size 418,853 bytes
- __UNIVERSAL_DATA_FOR_REHYDRATION__ script tag found and parsed successfully
- Author: mohs3njohari | Mohsen Johari
- Description: Replying to @sherveats pay me please 😂
- Region: IR, Music: original sound, CreateTime: 1787584168
- Hashtags list empty: ['']

## Concepts
- web scraping
- HTML parsing
- JSON extraction
- __UNIVERSAL_DATA_FOR_REHYDRATION__
- TikTok itemStruct

## Files
- `/tmp/tt/page.html`

_Importance: 5 · Confidence: 1_
