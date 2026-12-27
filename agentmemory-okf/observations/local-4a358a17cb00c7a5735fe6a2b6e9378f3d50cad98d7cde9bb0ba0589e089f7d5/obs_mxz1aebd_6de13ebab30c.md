---
type: CommandRun
title: Checked YouTube embed playability for two video IDs
description: Python fetched embed pages for ieXn7Tb7IoA and AywQegBaKho
resource: agentmemory://observation/obs_mxz1aebd_6de13ebab30c
tags: ["YouTube embed", "playability status", "commandrun"]
timestamp: 2026-12-22T18:25:08.089550+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 3
confidence: 1
---
# Summary

A Python script used curl to retrieve YouTube embed HTML for two video IDs and searched for playability-related markers. Neither embed page contained playabilityStatus or UNPLAYABLE, so no playability status detail was extracted from those pages.

## Facts
- Tool execute_code completed successfully with exit code 0.
- Fetched embed pages for video IDs ieXn7Tb7IoA and AywQegBaKho.
- Neither page contained "playabilityStatus" or "UNPLAYABLE".
- The substring "status" occurred 6 times in each page.
- Regex search for "playabilityStatus" returned no match for either video.

## Concepts
- YouTube embed
- playability status

_Importance: 3 · Confidence: 1_
