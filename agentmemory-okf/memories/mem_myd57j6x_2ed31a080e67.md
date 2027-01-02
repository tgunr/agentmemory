---
type: Fact
title: Shutting Down Eufy UV Printer — Abacus ChatLLM session, 2026-03-07
source: abacu
description: Shutting Down Eufy UV Printer — Abacus ChatLLM session, 2026-03-07
source: abacus | session: abacus:33f412d4e | date: 2026-03-07 | messages: 6
deployment: ChatLLM Deployment (8c5cbe314) | abacus_proje
resource: agentmemory://memory/mem_myd57j6x_2ed31a080e67
tags: ["abacus", "conversation", "chatllm", "abacus-session:33f412d4e", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:23:35.216Z
source: agentmemory
strength: 7
---
# Content

Shutting Down Eufy UV Printer — Abacus ChatLLM session, 2026-03-07
source: abacus | session: abacus:33f412d4e | date: 2026-03-07 | messages: 6
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: ?
models: RouteLLM, GEMINI_3_FLASH, OPENAI_GPT5_1
raw: ~/data/abacus-export/raw/33f412d4e.json | transcript: /home/davec/data/abacus-export/normalized/markdown/33f412d4e.md
record-sha256: 8dffc3be fbf04e32 79794c26 464e7b99 ed57842f 70d2d458 ec8046c3 e5ae026f | content-sha256: dc0f80c8 0185e4a9 fea0bffa e0a8e8a3 0bb7ba9d 9cd7ce2e 8a353e36 026a8ff5
USER [2026-03-07 21:44:15]: How do I shut down my Eufy UV printer to minimize in loss during overnight

ASSISTANT [2026-03-07 21:44:31]: To minimize ink loss and protect your printhead overnight, the best approach depends on whether you plan to use the printer the next day or leave it idle for a longer period.

### **Option 1: Keep Standby Mode (Recommended for Daily Use)**
If you are printing daily, it is generally more ink-efficient to leave the printer powered **ON** and in standby mode.
* **Automatic Flash Clean:** While idle, the printer performs a "Flash Clean" every 10 minutes. This uses a negligible amount of ink (approximately 0.000004 ml per channel) to keep the nozzles from drying out.
* **Avoids Heavy Priming:** Keeping it on prevents the system from thinking it has been "abandoned," which might trigger a more intensive cleaning cycle when you next try to print.
* **Auto-Maintenance:** If left idle for a full 24 hours, it will automatically perform a moisturizing cycle at midnight to protect the printhead.

### **Option 2: Safe Shutdown (Recommended for 24+ Hours of Idleness)**
If you do not plan to use the printer for more than a day, you should perform a **Safe Shutdown**. This process seals the printhead and uses moisturizing liquid to prevent clogs without the need for constant ink spitting.
* **How to do it:** Manually press and hold the power button for **5 seconds**.
* **What happens:** The printer will begin a "Safe Shutdown Moisturizing" process that takes about **7 minutes and 30 seconds**.
* **Ink Impact:** This uses about 0.33 ml of ink per channel once to prepare the head for storage. Once completed and in this "moisturized state," the machine consumes **no additional ink** or moisturizing fluid while it remains off.
* **Restarting:** Note that when you turn it back on to print, it will perform an "Ink Injection" to clear the moisturizing liquid, which consumes about 1.5 ml of ink per channel.

### **Summary of Ink Loss**
| State | Ink Loss (Per Channel) | Best For |
| :--- | :--- | :--- |
| **Standby (ON)** | < 1ml per day (total) | Overnight or same-day use. |
| **Safe Shutdown** | 0.33ml (shutdown) + 1.5ml (restart) | Leaving the printer for 2+ days. |

**Important Note:** Never pull the power plug or turn off the main power switch abruptly. This prevents the printhead from docking properly in its "cap," which can lead to the ink drying and permanently clogging the nozzles, requiring a much more expensive deep clean or printhead replacement later.

For more detailed maintenance rules, you can refer to the [eufyMake Maintenance Guide](https://www.eufymake.com/blogs/maintenance-guides/why-uv-print-head-need-high-maintenance) and their [Official Maintenance Strategy](https://www.eufymake.com/blogs/news/current-maintenance-rules-future-improvements).

USER [2026-03-07 21:46:11]: In the app make studio how do I determine how much is used on a print

ASSISTANT [2026-03-07 21:46:28]: Here’s how ink usage works in EufyMake Studio right now, and what you *can* and *can’t* see in the app.

### 1. What EufyMake Studio actually shows

Eufy’s own docs and user reports indicate:

- **Studio shows an *estimated ink usage* per print job** in the job details (usually after you slice/prepare the job, before you hit Print). This is a *theoretical* value based on coverage and layers, and it **does not include**:
  - pre-print priming ink
  - auto-cleaning / deep-clean / moisturizing cycles  
  That’s explicitly stated in Eufy’s maintenance docs: pre‑print priming ink “is not included in the ink usage estimation for each print project” [eufyMake maintenance rules](https://www.eufymake.com/blogs/news/current-maintenance-rules-future-improvements).

- Several testers note that **there is no true “per-print actual ml log” in the current software**, only estimates and cartridge percentage changes. Some users have been weighing cartridges to get real usage because Studio’s numbers don’t expose everything (maintenance, waste, etc.) [Reddit user feedback](https://www.reddit.com/r/eufyMakeOfficial/comments/1kfhrjs/eufy_make_e1_uv_printer_the_truth_they_dont_want/).

So: you can see an **estimated ink per job**, but not a fully accurate “total ml used including maintenance.”

---

### 2. Where to look in Make Studio (typical flow)

The UI may change slightly with updates, but generally:

1. **Open/prepare your project** in EufyMake Studio.
2. Select:
   - printer: your E1
   - material preset
   - layer stack (White / CMYK / Gloss, texture on/off, etc.).
3. Click whatever button is labeled like:
   - `Prepare`, `Slice`, or `Send to Device` (depends on version).
4. In the **job preview / summary panel** (often right side or in a popup before printing), look for:
   - Estimated time  
   - **Estimated ink usage** – may be:
     - a single combined figure (e.g. “Ink: 1.2 ml”), or  
     - split by channel (C / M / Y / K / W / Gloss) in some builds.

If you don’t see it:

- Check the **Device / Job queue** page in Studio (the screen that lists queued, printing, and completed jobs). Clicking on a job entry often opens a side panel with details, which may include estimated ink.

---

### 3. Practical way to estimate *true* cost per print

Because the app under-reports maintenance ink:

1. **Note the Studio estimate** for a job (e.g. 0.8 ml).
2. Run several *identical* prints in a row (say 10 pieces).
3. Before and after:
   - Weigh the relevant cartridges (or at least White + CMYK + Gloss) with a 0.01 g scale.
   - 1 g is very close to 1 ml for these inks (not exact, but close enough for costing).
4. Compute:  
   $$\text{actual ml per print} \approx \frac{\Delta \text{weight (g)}}{\text{\# prints}}$$  
   This “actual ml” will usually be **Studio estimate + maintenance overhead**.

Users comparing Studio’s estimate vs weight have found a consistent extra maintenance overhead per print, especially with frequent start/stop jobs [user reports](https://www.reddit.com/r/eufyMakeOfficial/comments/1oegv94/my_honest_experience_with_the_eufymake_e1_uv/).

---

### 4. Quick answer to your question

- **In Make Studio, you determine usage per print** by checking the **job details / summary** before printing (or in the job list), where it shows **estimated ink usage**.
- That value is **good for relative comparisons between settings**, but **undercounts total real-world usage** because it doesn’t include maintenance cycles.

If you tell me what you see on your screen (e.g., which tab you’re on and what buttons you have: “Print”, “Send”, “Estimate”, etc.), I can walk you tap‑by‑tap through exactly where it should be in *your* version of Studio.

USER [2026-03-07 21:47:55]: How many milliliters are in one of the cartridges

ASSISTANT [2026-03-07 21:48:01]: Based on official specifications and user reports, the ink and cleaning cartridges for the **eufyMake E1** have the following capacities:

*   **Ink Cartridges (CMYK, White, Gloss):** Each individual ink cartridge contains **100 ml** of ink.
*   **Cleaning Fluid Cartridge:** The cleaning fluid cartridge contains **380 ml** of liquid.

### **Important Details on Usable Ink**
While the cartridges are filled to these levels, you should be aware of how the printer handles "empty" states to protect the printhead:

*   **The 10% Lockout:** The printer software typically prevents you from printing if a cartridge drops to **10% (approx. 10 ml remaining)**. This is a safety feature to ensure the printhead never runs dry, which could cause permanent damage.
*   **Usable Volume:** Because of this 10% reserve, you effectively have about **90 ml of usable ink** per new cartridge for actual printing before the system requires a replacement.
*   **Cleaning Cartridge Waste:** The 380 ml cleaning cartridge is used both to supply cleaning fluid and to store waste ink. Users have reported that the maintenance system may signal a replacement is needed once about **300 ml** of the capacity has been utilized or filled with waste [user experience report](https://www.reddit.com/r/eufyMakeOfficial/comments/1oegv94/my_honest_experience_with_the_eufymake_e1_uv/).

### **Cost Context**
Eufy currently sells these as a **6-pack bundle** (CMYK + White + Gloss + Cleaning Fluid) for **$299 USD**. This means you are purchasing a total of 500 ml of ink and 380 ml of cleaning fluid per bundle [eufyMake pricing info](https://www.eufymake.com/blogs/buying-guides/how-much-does-uv-printing-cost).
