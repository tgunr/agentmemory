---
type: CommandRun
title: Checked macOS extended attributes on PDF files
description: Terminal inspection of file permissions and xattrs for ARRL Handbook, Onefinity Rotary PDF, and .DS_Store
resource: agentmemory://observation/obs_mxvshnb2_aa1b5eff422b
tags: ["macOS extended attributes", "xattr", "com.apple.quarantine", "kMDItemWhereFroms", "file permissions", "commandrun"]
timestamp: 2026-12-20T11:55:31.260716+00:00
source: agentmemory
session_id: local-5dc4aa84aed0b7c8c160747b6bd8254024ea06278137ee6a6f3eda5ebcd81af2
importance: 4
confidence: 1
---
# Summary

Ran ls -l@ and xattr commands to inspect permissions and extended attributes on three files in /Users/davec/Documents. The investigation confirmed neither PDF has the com.apple.fileprovider attribute, while Onefinity Rotary.pdf carries quarantine and download-origin metadata. The restrictive permissions on ARRL Handbook (owner-only access) contrast with the world-readable Onefinity PDF.

## Facts
- ARRL Handbook 2018.pdf: 271600 bytes, dated Jun 22 2018, permissions -rw------- (owner read/write only), no com.apple.fileprovider xattr
- Onefinity Rotary.pdf: 6418980 bytes, dated Apr 20 2026, permissions -rw-r--r--@, has xattrs: com.apple.lastuseddate#PS, com.apple.macl, com.apple.metadata:kMDItemWhereFroms, com.apple.quarantine; no com.apple.fileprovider xattr
- .DS_Store: 131076 bytes, dated Nov 19 05:27, permissions -rw-r--r--@, has com.apple.FinderInfo xattr
- Both PDFs lack the com.apple.fileprovider extended attribute
- Command exit code 1 due to xattr lookup failures for com.apple.fileprovider on both PDFs

## Concepts
- macOS extended attributes
- xattr
- com.apple.quarantine
- kMDItemWhereFroms
- file permissions

## Files
- `/Users/davec/Documents/Books/ARRL Handbook 2018.pdf`
- `/Users/davec/Documents/Onefinity Rotary.pdf`
- `/Users/davec/Documents/.DS_Store`

_Importance: 4 · Confidence: 1_
