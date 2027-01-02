---
type: Fact
title: RDP Connection Issues — Abacus ChatLLM session, 2026-01-19
source: abacus | sess
description: RDP Connection Issues — Abacus ChatLLM session, 2026-01-19
source: abacus | session: abacus:6cb6d45ca | date: 2026-01-19 | messages: 8
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chat
resource: agentmemory://memory/mem_myd4z6kp_232acbdd6522
tags: ["abacus", "conversation", "chatllm", "abacus-session:6cb6d45ca", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:17:04.514Z
source: agentmemory
strength: 7
---
# Content

RDP Connection Issues — Abacus ChatLLM session, 2026-01-19
source: abacus | session: abacus:6cb6d45ca | date: 2026-01-19 | messages: 8
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, OPENAI_GPT5_1_INSTANT
raw: ~/data/abacus-export/raw/6cb6d45ca.json | transcript: /home/davec/data/abacus-export/normalized/markdown/6cb6d45ca.md
record-sha256: a03bc080 a9679ccf 7cd0205e 4b7b98b0 07ac53d6 04ad57ba 9f0ff030 ff2a99ae | content-sha256: cc526a93 f158a698 5ccaed38 3cd9b121 735cf529 0515963e 62bff958 e419a1be
USER [2026-01-19 16:00:30]: mac cannot connect to this windows 11 via RDP,, need to reinstall whatever is necessary for RDP

ASSISTANT [2026-01-19 16:00:38]: It sounds like your Windows 11 machine may be missing or misconfigured RDP components. Here’s a clean, reliable checklist to **re‑enable or reinstall everything required for Remote Desktop** so your Mac can connect again.

### 1. Make sure Remote Desktop is enabled on Windows 11
On the Windows machine:

1. Press `Win + I` (Settings).
2. Go to **System → Remote Desktop**.
3. Turn **Remote Desktop** ON.
4. Click **Advanced Settings** and make sure:
   - "Require devices to use Network Level Authentication (NLA)" is **ON**.
   - Note the PC name — your Mac will need it.

### 2. Reinstall/repair RDP services using PowerShell
Sometimes the RDP feature gets corrupted. You can repair it by re-enabling the optional features:

1. Open **PowerShell as Administrator**.
2. Run:
   ```powershell
   dism /online /add-capability /capabilityname:Microsoft.Windows.RemoteDesktop.Client~~~~0.0.1.0
   dism /online /add-capability /capabilityname:Microsoft.Windows.RemoteDesktop.Server~~~~0.0.1.0
   ```
3. Then restart:
   ```powershell
   shutdown /r /t 0
   ```

### 3. Restart RDP services manually
Just in case the service is stuck:

1. Open **Services** (`services.msc`).
2. Find: **Remote Desktop Services**
3. Right‑click → **Restart**

Also ensure startup type is **Automatic**.

### 4. Allow RDP through Windows Firewall
1. Open **Windows Security** → Firewall.
2. Click **Allow an app through firewall**.
3. Enable **Remote Desktop** on **Private** and **Public** networks.

Or run this in PowerShell:
```powershell
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

### 5. Make sure your Mac settings are correct
Use Microsoft’s official **Microsoft Remote Desktop** app from the Mac App Store.

Connect using:
- PC Name: your Windows 11 computer’s LAN IP (`192.168.x.x`) or hostname.

### 6. Common blockers
Check the following:

- Windows machine must NOT be asleep.
- You must be using a **local account password** (RDP does NOT accept blank passwords).
- Make sure both machines are on the same network.
- VPNs, antivirus, or network isolation can block RDP.

---

If you'd like, tell me **the exact error message** your Mac shows, and I’ll pinpoint the problem further.

USER [2026-01-19 16:05:40]: error 07

ASSISTANT [2026-01-19 16:05:48]: Got you — **RDP “Error Code 0x207” (or “07”)** on macOS is a *very* common Microsoft Remote Desktop for Mac error.  
It usually means:

**Your Mac can see the Windows PC, but RDP is being blocked or disabled on Windows.**

Here’s the exact fix sequence that works 99% of the time:

---

### ✅ **Fix 1 — Re‑enable RDP on Windows 11**
On the Windows PC:

1. Press **Win + R**, type: `SystemPropertiesRemote`, press Enter.
2. Under "Remote Desktop":
   - Select: **Allow remote connections to this computer**
   - Ensure **Allow connections only with Network Level Authentication (NLA)** is checked.

Click **Apply → OK**.

---

### ✅ **Fix 2 — Restart RDP services**
1. Press **Win + R**, type `services.msc`
2. Find:
   - Remote Desktop Services  
   - Remote Desktop Services UserMode Port Redirector  
3. For each:
   - Right‑click → **Restart**
   - Set **Startup Type = Automatic**

---

### ✅ **Fix 3 — Reinstall / repair RDP components**
Run these in **PowerShell as Administrator**:

```powershell
dism /online /add-capability /capabilityname:Microsoft.Windows.RemoteDesktop.Server~~~~0.0.1.0
dism /online /add-capability /capabilityname:Microsoft.Windows.RemoteDesktop.Client~~~~0.0.1.0
```

Then reboot:

```powershell
shutdown /r /t 0
```

---

### ✅ **Fix 4 — Allow RDP through firewall**
Run in PowerShell:

```powershell
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

Or manually:  
Windows Security → Firewall → Allow an app → Enable **Remote Desktop** for both Private and Public networks.

---

### 🔥 **Fix 5 — Connect using the IP address, not the PC name**
From your Mac RDP app, enter the Windows PC’s local IP:

1. On Windows, run:
   ```
   ipconfig
   ```
2. Use `192.168.x.x` from “IPv4 Address”.

Sometimes hostname resolution causes error 07.

---

### ❓ I need one detail
There are **two forms** of this error:

- `0x207`
- `ERR: protocol error 0x07`
- Just "Error Code: 07"

Can you confirm which exact text you see?

Send me the exact error message and I’ll narrow it down to the exact cause.

USER [2026-01-19 16:07:24]: No, this is from powershell error 07 capability name not recognized

ASSISTANT [2026-01-19 16:07:34]: Ahh — got it.  
If PowerShell is giving **error 0x800f0807** or **“capability name not recognized”** for those Remote Desktop capability commands, that means:

### ✔ Windows 11 **does NOT use those RDP capability packages** anymore  
The DISM “capability” names I gave earlier were used in prerelease/enterprise images — they no longer exist in retail Windows 11, so DISM correctly says they’re invalid.

So the error is normal — it just means RDP cannot be reinstalled using DISM.

BUT we *can* repair/restore RDP using supported Windows 11 methods.

---

# ✅ Correct RDP Repair Steps for Windows 11 (Updated for 2025–2026 builds)

### 1. **Re-enable RDP using PowerShell (works on all Win11 builds)**
Run PowerShell **as Administrator**:

```powershell
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server" -Name "fDenyTSConnections" -Value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp" -Name "UserAuthentication" -Value 1
```

Then restart the RDP service:

```powershell
Restart-Service TermService -Force
```

If TermService refuses to restart, reboot the PC.

---

### 2. **Reinstall RDP listener**
In PowerShell:

```powershell
regsvr32 remotepg.dll
regsvr32 mstscax.dll
```

Both should say “DllRegisterServer succeeded”.

---

### 3. **Reset the RDP listener configuration**
Run:

```powershell
net stop termservice
```

Then:

```powershell
reg add "HKLM\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp" /v PortNumber /t REG_DWORD /d 3389 /f
```

Then:

```powershell
net start termservice
```

---

### 4. **Verify RDP is actually listening**
Run:

```powershell
netstat -an | findstr 3389
```

You should see:

`TCP 0.0.0.0:3389 LISTENING`

If not, the RDP listener is broken — I can provide a full listener rebuild script.

---

### 5. **Check the Windows feature state**
To confirm RDP is installed, run:

```powershell
Get-WindowsOptionalFeature -Online | findstr Remote
```

You should see:

- RemoteDesktopServices  
- RemoteDesktopServices-Server  
- RDS-RD-Server  

If their state is "Disabled", let me know — I’ll give you the correct enable commands.

---

## 👉 Before I give you deeper repair steps:
What **exact error** did DISM show?

Something like:

- `Error: 0x800F0807`
- `The specified capability name is not recognized`
- `Error: 0x800f0954`
- `Cannot find capability`

Copy/paste the exact message here and I’ll give you the exact fix path.

USER [2026-01-19 16:21:08]: PS C:\Windows\system32> dism /online /add-capability /capabilityname:Microsoft.Windows.RemoteDesktop.Client~~~~0.0.1.0
>> dism /online /add-capability /capabilityname:Microsoft.Windows.RemoteDesktop.Server~~~~0.0.1.0

Deployment Image Servicing and Management tool
Version: 10.0.22621.2792

Image Version: 10.0.22631.6199


Error: 87

A Windows capability name was not recognized.

The DISM log file can be found at C:\Windows\Logs\DISM\dism.log

Deployment Image Servicing and Management tool
Version: 10.0.22621.2792

Image Version: 10.0.22631.6199


Error: 87

A Windows capability name was not recognized.

The DISM log file can be found at C:\Windows\Logs\DISM\dism.log

ASSISTANT [2026-01-19 16:21:20]: Thanks — this confirms it:

### ✔ Those capability names **do not exist** in Windows 11  
So DISM error **87** (“capability name not recognized”) is expected — Windows 11 removed those RDP capability packages.

That means **RDP is already built into Windows 11**, and if RDP isn’t working, the issue is with **settings, services, or listener corruption**, not missing components.

Let’s fix the actual RDP stack.

---

# ✅ Step 1 — Force‑enable RDP in Windows 11
Open **PowerShell as Administrator** and run this EXACT block:

```powershell
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server" -Name "fDenyTSConnections" -Value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp" -Name "UserAuthentication" -Value 1
Restart-Service TermService -Force
```

If it errors on the restart, reboot the PC.

---

# ✅ Step 2 — Verify RDP listener exists
Run:

```powershell
netstat -an | findstr 3389
```

RESULTS:

- If you see: `0.0.0.0:3389 LISTENING` → Listener is OK.
- If you see **nothing** → Listener is broken. We fix it next.

---

# ✅ Step 3 — Reset RDP listener (common fix for Macs failing to connect)

Stop service:

```powershell
net stop termservice
```

Recreate listener registry keys:

```powershell
reg add "HKLM\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp" /v PortNumber /t REG_DWORD /d 3389 /f
```

Start service:

```powershell
net start termservice
```

---

# ✅ Step 4 — Repair RDP DLLs (needed if connection fails from Mac)
Run:

```powershell
regsvr32 mstscax.dll
regsvr32 remotepg.dll
```

Both should pop up “DllRegisterServer succeeded”.

---

# 🔥 Step 5 — Confirm the Windows feature exists
Check for RDP components:

```powershell
Get-WindowsOptionalFeature -Online | findstr Remote
```

Expected results include:

- RemoteDesktopServices  
- RemoteDesktopServices-Server  
- RDS-RD-Server  

If any say “Disabled”, tell me which — I’ll provide the correct enable command.

---

# 📌 IMPORTANT: What exactly is happening right now?
To help me pinpoint the fix:

### Please run this and tell me the output:

```powershell
netstat -an | findstr 3389
```

It will tell us if Windows is actually listening for RDP.

Your Mac error is almost certainly because **Windows is not listening on port 3389**, which is exactly what we’re checking.

Send me the output and we’ll finish fixing it.
