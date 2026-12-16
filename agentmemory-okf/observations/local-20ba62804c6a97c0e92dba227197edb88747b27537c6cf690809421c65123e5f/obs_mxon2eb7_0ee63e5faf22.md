---
type: file_write
title: Created inventory audit script
description: Writing inventory.py to parse HTML design data
resource: agentmemory://observation/obs_mxon2eb7_0ee63e5faf22
tags: ["HTML parsing with regex", "Data auditing", "JSON extraction", "web scraping", "file_write"]
timestamp: 2026-12-15T11:49:18.451363+00:00
source: agentmemory
session_id: local-20ba62804c6a97c0e92dba227197edb88747b27537c6cf690809421c65123e5f
importance: 5
confidence: 1
---
# Summary

A Python script was created and executed to audit the existing HTML-based design inventory. This allows for structured analysis of design metadata and identification of inconsistencies or duplicates in the landing and category pages.

## Facts
- The script `inventory.py` parses `audit/designs.html` and individual category files in `audit/cats/`.
- It uses regex to extract design attributes: `data-name`, `data-estkey`, `data-thumb`, `data-title`, and `data-ext`.
- The script outputs a summary of counts (extensions, badges, image attributes) and detects duplicates within categories.
- The raw extracted data is saved to `audit/inventory_raw.json`.

## Concepts
- HTML parsing with regex
- Data auditing
- JSON extraction
- web scraping

## Files
- `inventory.py`
- `audit/designs.html`
- `audit/inventory_raw.json`

_Importance: 5 · Confidence: 1_
