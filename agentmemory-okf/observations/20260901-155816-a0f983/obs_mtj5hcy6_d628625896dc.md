---
type: CommandRun
title: Inspected OKF bundle and OpenAI export ZIP
description: Mapped local directories and archive contents for consolidation.
resource: agentmemory://observation/obs_mtj5hcy6_d628625896dc
tags: ["OpenAI data export", "ZIP archive inventory", "OKF data bundle", "markdown files", "data consolidation", "ChatGPT conversation export", "commandrun"]
timestamp: 2026-09-01T20:59:23.208169+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 2
confidence: 1
---
# Summary

The command inventoried a local OKF-style data directory and a large OpenAI export archive. It confirmed a bundle of abacus hash-named markdown files plus incoming and raw abacus subdirectories, and showed that the export contains nested ChatGPT conversation and file archives alongside financial and contact CSVs. This establishes the source layout for any consolidation or ingestion work.

## Facts
- The command exited with code 0 and inspected local directories and a ZIP archive using find, ls, and unzip -l.
- /Users/davec/data/consolidated-okf contains bundle, incoming, incoming/abacus, raw, and raw/abacus directories.
- The bundle directory contains files named abacus__hex.md; the first entries shown are abacus__100885d42d.md, abacus__1018a07edf.md, abacus__101ac97f93.md, abacus__1021fddc4c.md, abacus__1044ef5fae.md, abacus__1066da0ece.md, abacus__10676c642c.md, abacus__106e976829.md, abacus__10897fd69a.md, and abacus__10a5699e26.md.
- /Users/davec/Downloads/OpenAI-export.zip is 188773721 bytes, dated Sep 1 2026 15:44, and contains 24 files.
- The ZIP includes large nested ChatGPT archives for Conversations and Files, a personalinfo archive, an ads archive, Financial invoice/charge/subscription CSVs, Contact Info CSVs, User Online Activity authentication and ads CSVs, and report.html.
- The Conversations nested ZIP is 130065512 bytes and the Files nested ZIP is 58164864 bytes.

## Concepts
- OpenAI data export
- ZIP archive inventory
- OKF data bundle
- markdown files
- data consolidation
- ChatGPT conversation export

## Files
- `/Users/davec/data/consolidated-okf`
- `/Users/davec/data/consolidated-okf/bundle`
- `/Users/davec/data/consolidated-okf/incoming/abacus`
- `/Users/davec/data/consolidated-okf/raw/abacus`
- `/Users/davec/Downloads/OpenAI-export.zip`
- `/Users/davec/data/consolidated-okf/bundle/abacus__100885d42d.md`

_Importance: 2 · Confidence: 1_
