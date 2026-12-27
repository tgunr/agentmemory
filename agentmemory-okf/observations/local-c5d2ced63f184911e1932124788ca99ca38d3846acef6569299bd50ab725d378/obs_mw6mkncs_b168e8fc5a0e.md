---
type: CommandRun
title: Enumerated SMB shares with smbutil statshares -a
description: Terminal command reported Samba SMB shares alpha and beta on macOS
resource: agentmemory://observation/obs_mw6mkncs_b168e8fc5a0e
tags: ["SMB", "Samba", "smbutil", "SMB 3.1.1", "SMB encryption", "SMB signing", "share enumeration", "macOS", "commandrun"]
timestamp: 2026-11-07T16:35:56.857775+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 2
confidence: 1
---
# Summary

The terminal command enumerated available SMB shares and exposed their Samba/SMB3 capabilities. The output shows two shares, alpha and beta, with alpha fully reported and beta truncated, so further share-specific checks may be needed.

## Facts
- Command `smbutil statshares -a` returned share names alpha and beta; beta output was truncated after SMB_CURR_ENCR.
- Alpha and beta report SERVER_NAME SAMBA, USER_ID 501, SMBV_NEG_SMB2_ENABLED, SMBV_NEG_SMB3_ENABLED, and SMB_VERSION SMB_3.1.1.
- SMB encryption algorithms AES_128_CCM_ENABLED, AES_128_GCM_ENABLED, AES_256_CCM_ENABLED, and AES_256_GCM_ENABLED were enabled; alpha SMB_CURR_ENCRYPT_ALGORITHM was OFF.
- Signing algorithms AES_128_CMAC_ENABLED and AES_128_GMAC_ENABLED were enabled; alpha SMB_CURR_SIGN_ALGORITHM was AES_128_GMAC, with SIGNING_SUPPORTED TRUE and EXTENDED_SECURITY_SUPPORTED TRUE.
- Alpha SMB_SHARE_TYPE was DISK; UNIX_SUPPORT, LARGE_FILE_SUPPORTED, OS_X_SERVER, DFS_SUPPORTED, FILE_LEASING_SUPPORTED, DIR_LEASING_SUPPORTED, and MULTI_CREDIT_SUPPORTED were TRUE; QUERYINFO_NOT_SUPPORTED was TRUE.
- Alpha compression settings were COMPRESSION_IO_THRESHOLD 4096, COMPRESSION_CHUNK_LEN 262144, and COMPRESSION_MAX_FAIL_CNT 5; all listed write/read compression counters were 0, including WRITE_COMPRESSION_CNT.
- Alpha SESSION_RECONNECT_TIME was 2026-11-06 13:51:33 and SESSION_RECONNECT_COUNT was 2.

## Concepts
- SMB
- Samba
- smbutil
- SMB 3.1.1
- SMB encryption
- SMB signing
- share enumeration
- macOS

_Importance: 2 · Confidence: 1_
