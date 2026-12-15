---
type: Error
title: File search failed with OS error 11
description: Ripgrep encountered resource deadlock while searching /Users/davec
resource: agentmemory://observation/obs_mx78ionl_61e631bfc17e
tags: ["ripgrep error", "resource deadlock avoided", "os error 11", "error"]
timestamp: 2026-12-03T07:29:59.121839+00:00
source: agentmemory
session_id: local-ad9a66dea868eed9510319c6fa54fcc2577022116e13bc5ebe6757ff9a64afe3
importance: 4
confidence: 1
---
# Summary

An attempt to search for 'kilo.json' in the user's home directory failed because ripgrep encountered multiple OS error 11 (resource deadlock avoided) errors. This prevented a successful file search and likely indicates issues with file system access or specific file locks in the target directories.

## Facts
- Tool: search_files using ripgrep (rg)
- Search pattern: "kilo\.json"
- Error: "Resource deadlock avoided (os error 11)"
- The error occurred while traversing various user document directories like GarageBand, embedXcode, and Typinator

## Concepts
- ripgrep error
- resource deadlock avoided
- os error 11

## Files
- `/Users/davec`

_Importance: 4 · Confidence: 1_
