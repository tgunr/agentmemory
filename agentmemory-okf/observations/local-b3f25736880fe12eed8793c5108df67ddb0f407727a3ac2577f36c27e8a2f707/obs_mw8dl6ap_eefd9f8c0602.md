---
type: FileRead
title: Unicode NFD/NFC filename troubleshooting on SMB shares
description: Reference for samba-mount-access covering macOS to Linux/Windows SMB name mismatches
resource: agentmemory://observation/obs_mw8dl6ap_eefd9f8c0602
tags: ["Unicode NFD/NFC normalization", "SMB share filenames", "macOS filename normalization", "rsync vanished files", "Python os.scandir bytes surrogateescape", "server-side file rename", "samba-mount-access", "fileread"]
timestamp: 2026-11-08T21:59:57.213617+00:00
source: agentmemory
session_id: local-b3f25736880fe12eed8793c5108df67ddb0f407727a3ac2577f36c27e8a2f707
importance: 6
confidence: 1
---
# Summary

The skill reference explains why macOS may fail to see SMB files whose names were stored in NFD while the server holds decomposed bytes. It provides diagnosis commands and a server-side rename workflow, with safety rules for duplicate targets, size verification, logging, and large-share scanning.

## Facts
- SMB shares from Linux/Windows or byte-passing tools can store decomposed NFD names while macOS requests composed NFC names, making files look missing client-side but intact server-side.
- Classic symptom is rsync reporting a file has vanished with error code 3; Python os.path.lexists returns False while os.scandir(b'/Volumes/x') still lists the entry; DirEntry.stat works but os.lstat on the entry path can fail after the directory cache expires.
- Finder or Terminal may display the name correctly because they use the cached directory entry rather than a fresh lookup; garbled names such as Seperat”r or €er‡evelik indicate MacRoman/CP1254 mojibake, not an NFC/NFD problem.
- Diagnosis compares server storage with Mac resolution: run a server-side Python os.walk over byte paths, decode with utf-8 surrogateescape, and print names where unicodedata.normalize('NFC', s) differs from s; then check os.path.lexists for both NFC and NFD forms on the Mac.
- Both Mac checks False while the server listing shows the file confirms an NFD mismatch; use os.scandir on bytes with surrogateescape to reveal exact stored bytes, because printing a str path in a traceback can hide which normalization was used.
- Fix is to rename on the server, never over the mount: copy scripts/nfc_rename.py to the host, run it with the target directory and --apply, then verify from the Mac with a dry-run rsync and a count of has vanished messages expecting zero.
- Renaming over the mount is unreliable because the same re-normalization can affect rename(2) arguments and make the source path fail mid-run; the server filesystem has no such ambiguity because bytes are bytes.
- Safety rules: refuse to rename onto an existing target; if an NFC twin exists, compare sizes and report identical-size duplicates as safe for user deletion while different-size pairs are two real files needing a human decision; never auto-delete.
- Verify size after every rename and roll back on mismatch; log mappings to /tmp/nfc-renames.tsv and tell the user, because renames break saved paths, slicer jobs, and symlinks that referenced the old bytes.
- A U+FFFD replacement character in a stored name cannot be fixed by normalization because the original character is gone; strip the replacement character and any orphaned combining mark after it and accept a slightly different name.
- On large shares, scan only directories of interest with --dirs FILE; a full os.walk of a multi-TB design share can take minutes and time out an SSH call, while a targeted sweep of 10 directories finished instantly.

## Concepts
- Unicode NFD/NFC normalization
- SMB share filenames
- macOS filename normalization
- rsync vanished files
- Python os.scandir bytes surrogateescape
- server-side file rename
- samba-mount-access

## Files
- `references/unicode-filenames.md`
- `scripts/nfc_rename.py`

_Importance: 6 · Confidence: 1_
