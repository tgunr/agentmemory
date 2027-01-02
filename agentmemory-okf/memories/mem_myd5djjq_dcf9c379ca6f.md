---
type: Fact
title: Rounded Stock Calculator — Abacus ChatLLM session, 2026-04-20
source: abacus | s
description: Rounded Stock Calculator — Abacus ChatLLM session, 2026-04-20
source: abacus | session: abacus:1199b292ca | date: 2026-04-20 | messages: 40
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project:
resource: agentmemory://memory/mem_myd5djjq_dcf9c379ca6f
tags: ["abacus", "conversation", "chatllm", "abacus-session:1199b292ca", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:28:15.409Z
source: agentmemory
strength: 7
---
# Content

Rounded Stock Calculator — Abacus ChatLLM session, 2026-04-20
source: abacus | session: abacus:1199b292ca | date: 2026-04-20 | messages: 40
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, GEMINI_3_FLASH, CLAUDE_V4_6_SONNET, CLAUDE_V4_6_SONNET_LOW, OPENAI_GPT5_3_INSTANT, OPENAI_GPT5_2
raw: ~/data/abacus-export/raw/1199b292ca.json | transcript: /home/davec/data/abacus-export/normalized/markdown/1199b292ca.md
record-sha256: 0153025d 6f7c5746 adcb4a34 ac16718b ae51c9b3 3a40c619 93c2be13 caf34c6b | content-sha256: 6036d978 a78e7ef5 3015b2a1 bc2a714f 1c381875 ca6e7ede e104cb24 9499ff4f
USER [2026-04-20 22:28:07]: If I have a piece of wood stock 2.75 in x and y, what would be the diameter of the circle inscribing that?

ASSISTANT [2026-04-20 22:28:27]: For a square piece of wood stock measuring 2.75 inches in both the X and Y dimensions, there are two ways to interpret "a circle inscribing that" depending on whether you want the circle inside or outside the square:

*   **Inscribed Circle (Inside the square):** The diameter of the largest circle that can fit entirely inside the 2.75" square is equal to the side length, which is **2.75 inches**.
*   **Circumscribed Circle (Enclosing the square):** If you are looking for the diameter of a circle that completely encloses the square (the circle that "inscribes" the square's corners), the diameter is equal to the diagonal of the square. Using the Pythagorean theorem ($$d = \sqrt{2.75^2 + 2.75^2}$$), this diameter is approximately **3.89 inches**.

Given you are working with CNC files like the attached `Cut Line.ngc`, if you are trying to determine the minimum round stock size needed to cut this square, you would need at least a **3.89-inch** diameter circle.

USER [2026-04-22 20:46:29]: Look at this g-code that was created by Aspire. Notice how the Z goes to zero and then it goes up. It should be going down, shouldn't

ASSISTANT [2026-04-22 20:46:44]: Yes, you're right to question it — but it's actually **correct for a rotary/wrap axis (4th axis) toolpath**, and here's why:

This is a **WrapY (rotary) toolpath** on the **Onefinity Redline**, where the **A axis is the rotational axis** (wrapping around a cylinder). In this context:

- **Z = 0** is the **surface of the cylinder** (the stock surface)
- **Z = 0.8** is the **safe/retract height** (above the stock)
- **Z = 0.3797 and 0.1898** are **intermediate depths** (cutting into the stock)

So the Z progression is:
1. `G0Z0.8000` → Safe height (retract)
2. `G0Z0.5000` → Approach height
3. `G1Z0.3797` → First cut depth
4. `G1Z0.1898` → Second cut depth
5. `G1Z0.0000` → **Final/deepest cut** (at the surface)

This is **stepping down in passes**, which is normal. The Z values are **decreasing** (0.5 → 0.3797 → 0.1898 → 0.0), meaning the tool **is going down** — it just doesn't go negative because Z=0 is the target surface.

**The only concern** would be if your **material origin (Z zero) is set incorrectly** in Aspire. If Z=0 was set to the **center of the cylinder** instead of the **surface**, then the tool would never actually cut. But if Z=0 is the cylinder surface, the code is correct.

Where did you set your Z zero in Aspire — at the **surface** or the **center** of the stock?

USER [2026-04-22 20:47:28]: So you're saying Z zero should equal the 2.5 height?

ASSISTANT [2026-04-22 20:47:35]: Yes, exactly! For this rotary/wrap toolpath:

- **Z = 0** = the **surface of your cylinder** (the top of your 2.75" stock, i.e., the radius = **1.375"** from center)
- The tool cuts **down from the surface**, so Z goes from 0.5 → 0.3797 → 0.1898 → 0.0

So when you set Z zero on your Onefinity, you should be touching off the **surface of the round stock**, not the center. The deepest cut (`G1Z0.0000`) just means the tool reaches the stock surface at full depth — it's a **rounding toolpath**, so it's essentially skimming/shaping the outside of the cylinder down to a finished round profile.

Does that match how you have your Z zero set up on the machine?

USER [2026-04-22 20:48:19]: So then I should be setting the Z off of the highest point on the stock, right?

ASSISTANT [2026-04-22 21:05:08]: Exactly! You should set your **Z-zero at the highest point (the apex) of your stock cylinder**.

In a rotary setup like this, the software assumes a specific distance between the rotary center and the material surface. By touching off at the highest point of your 2.75" stock, you are telling the machine, "This is where the material starts."

#### Why this matters for your g-code:
Looking at the file again, your deepest cut is `Z0.0000`. 
*   If you set **Z-zero at the top of the stock**, the tool will finish its cut exactly at that surface level.
*   If you had set **Z-zero at the center of the stock**, the tool would be hovering 1.375" in the air (the radius) and never actually touch the wood.

#### Pro-Tip for Onefinity Rotary:
When zeroing the X and Y (or A) axes, you want the bit to be perfectly centered over the middle of the rotary axis. But for **Z**, you always touch off the physical "top" of the wood you are about to round.

Because your stock is currently square (2.75" x 2.75"), that "highest point" is the middle of the flat face facing the router. Once the rounding toolpath is done, that point will become the surface of your new 2.75" diameter cylinder.

USER [2026-04-22 21:06:16]: But I want the cylinder to be 2.5, not 2.75.

ASSISTANT [2026-04-22 21:06:23]: In that case, the G-code you have right now is **configured incorrectly for your goal**.

Currently, your G-code's lowest point is **Z0.0**, which means it is designed to skim the surface without cutting into it. if you want to turn a **2.75" square** into a **2.5" cylinder**, your tool needs to cut **0.125" deeper** than the current surface.

Here is how you need to fix this in **Aspire** and at the **Machine**:

### 1. In Aspire (The "Correct" Way)
You need to change your **Job Setup**:
*   **Material Size:** Set this to **2.5 inches** (your target diameter).
*   **Z-Zero Position:** Ensure it is set to the **Cylinder Surface**.
*   **Toolpath:** Recalculate your Rounding Toolpath.
*   **Result:** When you do this, Aspire will realize the stock you are putting on the machine (2.75") is larger than the target (2.5"). The G-code Z-values will likely start **above zero** (e.g., `Z0.125`) to clear the extra 0.125" of wood on the radius and work their way down to `Z0.0`.

### 2. At the Onefinity (The "Quick Fix")
If you don't want to go back into Aspire, you can "trick" the machine, though it’s a bit riskier:
*   Instead of zeroing on the surface of the 2.75" stock, you would move the bit down **0.125" into the wood** and set Z-Zero there. 
*   **Wait!** This is risky because your `G0` moves (like `G0Z0.5`) will now be 0.125" lower than expected, which might cause the bit to hit the corners of the square stock during rapid movements.

### 3. Verification of the Math
*   **Current Stock Radius:** 1.375" (Half of 2.75")
*   **Target Radius:** 1.25" (Half of 2.5")
*   **Difference:** 0.125"

**Conclusion:** Your current G-code `Z0.0` is effectively pointing at a 2.75" diameter. To get a 2.5" diameter, your G-code needs to reach a Z-depth that is **-0.125** relative to your current 2.75" surface, **OR** you need to redefine your Z-Zero in Aspire as a 2.5" cylinder so `Z0` represents the 2.5" mark.

**Recommendation:** Go back into Aspire, set your **Job Size (Diameter) to 2.5"**, and recalculate. This ensures your "Safe Z" heights are actually safe for the 2.75" block you are putting on the machine.

USER [2026-04-22 21:10:57]: Okay, I reset the aspire to surface cylinder with a 2.5 stock, but looking at this G-code now, I don't understand: how does it know how to rise above Z0 the correct amount, which in this case would be 0.25? What if the stock were three inches? If it's only going to go up 0.25, then it would be cutting deep.

ASSISTANT [2026-04-22 21:11:10]: That's a great question, and it gets to the heart of how Aspire handles rotary toolpaths. The honest answer is:

**It doesn't automatically know.**

Aspire generates the G-code based purely on the **diameter you told it** (2.5"). It has no idea what physical stock you actually put on the machine. So:

- `G0Z0.5` (safe height) = **0.5" above the 2.5" cylinder surface** — that's all it knows
- If you put **3" stock** on the machine and zero off the top, the corners of the square stock extend **0.25" above** your Z-zero point, meaning those `G0` rapid moves at `Z0.5` would only clear the corners by **0.25"** — which might be fine, or might not depending on the geometry

### The Key Principle:
**Aspire assumes you will always start with stock that is close to (but slightly larger than) your target diameter.** The responsibility is on YOU to:

1. **Pre-turn or pre-round your stock** close to the target diameter before running the toolpath, OR
2. **Make sure your safe Z height is large enough** to clear the corners of whatever stock you are actually using

### For Your Specific Case:
- 2.75" square stock → corners extend **~1.944"** from center (half the diagonal), vs. 1.25" target radius
- That means corners stick up **0.694"** above your Z-zero
- Your safe height is only `Z0.5` — **the corners would be hit during rapids!**

This is why it's generally recommended to **rough-round your stock first** (on a lathe or bandsaw) before running a CNC rounding toolpath.

USER [2026-04-22 21:12:48]: So then I should set the offset, or the safe value, to be above the highest corner.

ASSISTANT [2026-04-22 21:12:56]: Exactly right! You nee

… [49151 chars omitted — full transcript in /home/davec/data/abacus-export/normalized/markdown/1199b292ca.md] …

ementById('Z1').textContent     = ceil3(Hmax + 0.05) + '"';
    document.getElementById('Z2').textContent     = ceil3(Hmax + 0.10) + '"';
    document.getElementById('Zhome').textContent  = ceil3(Hmax + 0.15) + '"';

    buildTable(Bd);

    var sb = document.getElementById('status-box');
    if(Dr > S){
      sb.className = 'status-card status-err';
      sb.textContent = '⛔ Roughing target Dr (' + r4(Dr) + '") exceeds stock size S (' + r4(S) + '"). Reduce allowance or increase stock.';
    } else if(D > S){
      sb.className = 'status-card status-err';
      sb.textContent = '⛔ Final diameter D (' + r4(D) + '") exceeds stock size S (' + r4(S) + '").';
    } else if(zoffR < 0){
      sb.className = 'status-card status-warn';
      sb.textContent = '⚠ Roughing Z-offset is negative — Dr is larger than S. Reduce allowance.';
    } else {
      sb.className = 'status-card status-ok';
      sb.textContent = '✓ Settings look good! Run roughing pass first (Z0 = ' + r4(cupR) + '" above center), then finishing pass (Z0 = ' + r4(cupF) + '" above center).';
    }
  }

  calc();
</script>
</body>
</html>
```

### How to save and use it:
1. **Copy** all the code above.
2. **Open Notepad** (or any text editor) on your computer.
3. **Paste** the code and save the file as `CNC_Rotary_Calculator.html`.
4. **Double-click** the file anytime to open it in your browser — no internet connection needed!

It will work completely offline, right from your desktop or a USB drive you keep in the shop.
