---
type: file_write
title: Created Amazon Chrome cookie extraction script
description: Write-only Python script at /tmp/amazon_extract_chrome_cookies.py
resource: agentmemory://observation/obs_my1gno6k_3b11251d593c
tags: ["macOS Chrome cookie decryption", "PBKDF2-HMAC-SHA1", "AES-CBC", "SQLite cookies database", "secure file permissions", "file_write"]
timestamp: 2026-12-24T11:10:53.996850+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 6
confidence: 1
---
# Summary

The agent created a Python utility for extracting Amazon-related cookies from the local macOS Chrome profile. The script copies and reads the Chrome Cookies SQLite database, decrypts encrypted cookie values with the Chrome Safe Storage key, and writes private JSON output. It is designed to expose only metadata when reporting results.

## Facts
- The write_file operation created /tmp/amazon_extract_chrome_cookies.py with 2618 bytes and verified lint status ok.
- The script extracts cookies whose host_key matches '%amazon.%' from the local Chrome Default profile Cookies SQLite database.
- It copies the database to a temporary file before reading it with SQLite.
- It obtains the macOS Chrome Safe Storage password via the security command, derives a key with PBKDF2-HMAC-SHA1 using saltysalt, 1003 iterations, and a 16-byte output, then decrypts encrypted_value using AES-CBC with an all-space IV after the v10 prefix.
- It strips PKCS padding and handles Chrome 130+ data prefixed by sha256(host_key).
- It converts expires_utc by dividing by 1_000_000 and subtracting 11644473600, maps SameSite values, and writes a JSON array to the path passed as argv[1] with mode 0600.
- It prints only domain, cookie name, value length, and expiry, not cookie values.

## Concepts
- macOS Chrome cookie decryption
- PBKDF2-HMAC-SHA1
- AES-CBC
- SQLite cookies database
- secure file permissions

## Files
- `/tmp/amazon_extract_chrome_cookies.py`

_Importance: 6 · Confidence: 1_
