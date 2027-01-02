---
type: Fact
title: Unison Sync Issue — Abacus ChatLLM session, 2026-01-28
source: abacus | session:
description: Unison Sync Issue — Abacus ChatLLM session, 2026-01-28
source: abacus | session: abacus:10897fd69a | date: 2026-01-28 | messages: 26
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatll
resource: agentmemory://memory/mem_myd50pxu_da6e32d16df0
tags: ["abacus", "conversation", "chatllm", "abacus-session:10897fd69a", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:18:16.175Z
source: agentmemory
strength: 7
---
# Content

Unison Sync Issue — Abacus ChatLLM session, 2026-01-28
source: abacus | session: abacus:10897fd69a | date: 2026-01-28 | messages: 26
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, CLAUDE_V4_5_HAIKU, OPENAI_GPT5_1_INSTANT, OPENAI_GPT5_1, OPENAI_GPT5_2_THINKING, GEMINI_3_FLASH, CLAUDE_V4_5_SONNET
raw: ~/data/abacus-export/raw/10897fd69a.json | transcript: /home/davec/data/abacus-export/normalized/markdown/10897fd69a.md
record-sha256: 67f17187 19c96a13 f397962c 60ad1c1d 9e342711 2058b468 59af80ec 1788ee28 | content-sha256: f772355b b1554c42 df08da28 1708624a 24ca746a e8e93280 f18c43aa 1e153418
USER [2026-01-28 13:44:28]: unison has been running for three days syncing a very large folder and now hanging at `[update] Setting archive for //Mini.local//Users/davec/Library/Mobile Documents/com~apple~CloudDocs/3CL/design/Laser` what should I do?

ASSISTANT [2026-01-28 13:44:34]: This looks like Unison is stuck while trying to update the archive metadata for a specific path. Here are some steps to try:

1. **Force quit Unison** - Stop the current process (Ctrl+C or force quit). The archive should be in a consistent state even if interrupted during metadata updates.

2. **Check disk space** - Verify you have sufficient free space on both sides of the sync, especially on the Mini.local machine. Archive updates can fail silently if disk space is low.

3. **Verify the path exists** - Make sure the directory at `//Mini.local//Users/davec/Library/Mobile Documents/com~apple~CloudDocs/3CL/design/Laser` actually exists and is accessible. iCloud CloudDocs paths can sometimes be problematic.

4. **Clear the archive** - If the above doesn't help, you can delete the Unison archive files and restart:
   - Find your Unison archive directory (typically `~/.unison/` on macOS)
   - Back it up first, then delete the `.unisonarchive` files related to this sync
   - Run Unison again - it will rebuild the archive (slower first run, but may resolve the hang)

5. **Check for permission issues** - Ensure the user running Unison has read/write permissions to both the source and destination, especially for the CloudDocs folder which can have restrictive permissions.

6. **Try with verbose logging** - Run Unison with `-logfile` and `-debug all` flags to see exactly where it's hanging:
   ```
   unison -logfile /tmp/unison.log -debug all <your-profile>
   ```

7. **Update Unison** - If you're on an older version, try updating to the latest version as there may be bug fixes for archive handling.

The CloudDocs path is particularly tricky since iCloud can lock files or have sync conflicts. That might be the root cause here.

USER [2026-01-28 13:46:29]: How can I tell when that last message occurred? Maybe I should wait longer? It chugged along for three days on thousands of files.

ASSISTANT [2026-01-28 13:46:35]: Good question. You can check when that message was logged by:

1. **Look at the terminal output timestamp** - If your terminal shows timestamps, check when that line appeared.

2. **Check the log file** - If you ran Unison with `-logfile`, check the modification time of that log file:
   ```
   ls -l /tmp/unison.log
   stat /tmp/unison.log
   ```
   The timestamp will tell you when it last wrote to the log.

3. **Use `lsof` to see if Unison is still active** - This will show if the process is actually doing anything:
   ```
   lsof -p <unison-pid>
   ```
   If file handles are changing, it's still working. If they're static, it's hung.

4. **Monitor system activity** - Check Activity Monitor (macOS) to see if Unison is using CPU/disk I/O. If it's at 0% CPU and 0% disk activity for several minutes, it's likely hung.

Given that it chugged along for three days on thousands of files, **waiting a bit longer might be reasonable** - but only if you see signs of activity (CPU usage, disk I/O, or log file updates). If the log hasn't been updated in 30+ minutes and there's no system activity, it's probably stuck.

The CloudDocs folder is known to be slow and problematic with Unison, so a multi-day sync isn't unusual. But if there's genuinely no activity, force quitting and trying the archive rebuild approach is your best bet.

USER [2026-01-28 13:50:36]: $ pstree -sp 38035
-+= 38035 davec /Applications/Unison.app/Contents/MacOS/Unison -debug verbose laser
 \--= 38046 davec ssh -l davec pve.local -e none unison -server __new-rpc-mode

ASSISTANT [2026-01-28 13:50:42]: Good diagnostic! The process tree shows Unison is still running and has an active SSH connection to `pve.local`. This means it's not completely hung at the OS level.

However, the fact that it's been stuck on that one archive update message for an unknown duration is concerning. Here's what I'd do:

1. **Check if there's recent activity** - Monitor the log file in real-time to see if anything is changing:
   ```
   tail -f /tmp/unison.log
   ```
   or if you didn't use a log file, try:
   ```
   lsof -p 38035 | grep -E "\.unisonarchive|design/Laser"
   ```
   to see if file handles are being accessed.

2. **Give it a reasonable timeout** - Since it synced thousands of files over 3 days, waiting another 30-60 minutes might be fair. But only if you see evidence of activity (log updates, file handle changes).

3. **If truly stuck, kill it gracefully**:
   ```
   kill 38035
   ```
   This will terminate both the main process and the SSH tunnel. Unison should have checkpointed enough state that restarting won't lose progress.

4. **On restart**, consider adding `fastcheck = true` to your Unison profile if you haven't already - it can speed up archive operations on large syncs.

The CloudDocs path is still my suspicion for the culprit. You might also want to exclude that specific folder temporarily to see if the rest of the sync completes, then handle CloudDocs separately.

USER [2026-01-28 13:52:19]: $ lsof -p 38046
COMMAND   PID  USER   FD   TYPE             DEVICE SIZE/OFF                NODE NAME
ssh     38046 davec  cwd    DIR               1,16     2144              914692 /Users/davec/Library/Mobile Documents/com~apple~CloudDocs/3CL/design
ssh     38046 davec  txt    REG               1,16  1556464 1152921500312560394 /usr/bin/ssh
ssh     38046 davec  txt    REG               1,16    73640           250365748 /Library/Preferences/Logging/.plist-cache.V2zFnlp0
ssh     38046 davec  txt    REG               1,16  2299152 1152921500312560823 /usr/lib/dyld
ssh     38046 davec    0   PIPE 0x2b7417c7b70ed41c    16384                     ->0x67dd27dd9ea7c283
ssh     38046 davec    1u   CHR                3,2      0t0                 336 /dev/null
ssh     38046 davec    2u   CHR              16,12    0t376                2097 /dev/ttys012
ssh     38046 davec    3u  IPv4 0x8234fcf3d7d9c1f7      0t0                 TCP 10.1.2.7:60230->pve.local:ssh (ESTABLISHED)
ssh     38046 davec    4   PIPE 0x2b7417c7b70ed41c    16384                     ->0x67dd27dd9ea7c283
ssh     38046 davec    5   PIPE 0x30478162429b0bd5    16384                     ->0xd8a80a823d1def22
ssh     38046 davec    6u   CHR              16,12    0t376                2097 /dev/ttys012
(davec) (base) davec@Mini:/Users/davec
$ lsof -p 38035 | grep -E "\.unisonarchive|design/Laser"
(davec) (base) davec@Mini:/Users/davec

ASSISTANT [2026-01-28 13:52:31]: Here’s what your `lsof` results indicate—and what to do next.

### What we see

#### 1. **The ssh process (PID 38046)**  
It still has:
- An **established TCP connection** to `pve.local:ssh`
- A **cwd** inside the CloudDocs folder:
  ```
  /Users/davec/Library/Mobile Documents/com~apple~CloudDocs/3CL/design
  ```

This means the remote side is still connected and waiting—or blocked.

#### 2. **The main Unison process (PID 38035)**  
Your `lsof -p 38035 | grep ...` returned *nothing*.

This means:
- Unison is **not actively reading or writing** any `.unisonarchive` file
- It is **not accessing the Laser folder** that it claims it's updating the archive for
- So it's **not doing I/O**, but also not dead (since the ssh subprocess lives)

This usually indicates a **deadlock or blocking RPC**, which Unison sometimes hits when syncing iCloud-managed paths.

### What you should do now

#### Step 1 — Check if Unison is using CPU  
In Activity Monitor or CLI:
```
ps -o pid,%cpu,%mem,command -p 38035
```
- If CPU is **0.0% for many minutes**, it's hung.
- If CPU is >0.1%, it may still be thinking, but usually archive updates are low-CPU but high-I/O... and it is *not* performing any I/O.

#### Step 2 — Check if the remote unison is alive  
Run this manually:
```
ssh davec@pve.local 'pgrep -fl unison'
```
If the remote process is gone or hung, the local unison will wait forever.

#### Step 3 — It is safe to kill it  
Given:
- No I/O
- Stuck on an archive operation
- SSH connection still open but idle
- Large CloudDocs trees often cause issues

You can safely kill the main process:

```
kill 38035
```

If it doesn’t die:

```
kill -9 38035
```

The `.unisonarchive` files are resilient; incomplete syncs are expected.

### Step 4 — Restart the sync with flags that help CloudDocs

#### Highly recommended for iCloud folders:
Add to your profile:

```
fastcheck = true
ignore = Name .DS_Store
prefer = local
```

**Or even better:** Exclude CloudDocs entirely and sync it separately—iCloud's hidden file attributes and delayed file hydration break Unison.

### Step 5 — If it hangs again at the same place  
That specific folder (`design/Laser`) might contain:
- iCloud placeholder files (zero-byte stubs)
- Files still downloading from iCloud
- Files with Apple-proprietary metadata  
  (`com.apple.CloudDocs.*` ex

… [77529 chars omitted — full transcript in /home/davec/data/abacus-export/normalized/markdown/10897fd69a.md] …

They are much better at handling "sparse" files than Unison.
- If it's for **development/work**: Move the files out of `~/Library/Mobile Documents/` into a standard folder like `~/Documents/Projects`. iCloud's "Optimize Mac Storage" feature is what's killing Unison here—it's deleting the local data to save space, forcing Unison to re-download it.

---

### If you MUST use Unison for this folder:

You have to "hydrate" the folder first so the files are actually local. You can do this via the command line so you don't have to click every file in Finder:

```bash
# This forces macOS to download every file in that directory
find "/Users/davec/Library/Mobile Documents/com~apple~CloudDocs/3CL/design/Laser" -type f -exec brctl download {} +
```
*Note: `brctl` is the iCloud control tool on macOS.*

**Wait for that command to finish.** You can monitor the progress in Finder (look for the little circular download progress icons). Once they are all solid icons, run Unison. It will still read them once to build the archive, but it will be reading from your **local SSD** instead of the **internet**, which will take minutes instead of days.

### Summary Recommendation:
1. **Kill Unison.**
2. Run the `brctl download` command above.
3. Once downloads are done, run Unison with `fastcheck = true`.
4. **Long term:** Move this folder out of iCloud if you intend to sync it with Unison regularly. iCloud and Unison are "competing" sync engines and they will eventually corrupt each other's metadata.
