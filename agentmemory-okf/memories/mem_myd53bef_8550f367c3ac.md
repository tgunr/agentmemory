---
type: Fact
title: Vertical Spacing in Aspire — Abacus ChatLLM session, 2026-02-12
source: abacus |
description: Vertical Spacing in Aspire — Abacus ChatLLM session, 2026-02-12
source: abacus | session: abacus:15ae35c440 | date: 2026-02-12 | messages: 12
deployment: ChatLLM Deployment (8c5cbe314) | abacus_projec
resource: agentmemory://memory/mem_myd53bef_8550f367c3ac
tags: ["abacus", "conversation", "chatllm", "abacus-session:15ae35c440", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:20:18.937Z
source: agentmemory
strength: 7
---
# Content

Vertical Spacing in Aspire — Abacus ChatLLM session, 2026-02-12
source: abacus | session: abacus:15ae35c440 | date: 2026-02-12 | messages: 12
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, GEMINI_3_FLASH
raw: ~/data/abacus-export/raw/15ae35c440.json | transcript: /home/davec/data/abacus-export/normalized/markdown/15ae35c440.md
record-sha256: d5add327 9ce93a35 f3588fc7 de45fef0 91b5c8e5 94d6fabe 49b89031 b2a485b3 | content-sha256: e8c6070f 321ecc99 ecc2ce08 6bb4e91d 7957f0a2 bea5745c ae032a45 35b778c3
USER [2026-02-12 14:35:36]: In Aspire how can i evenlu space text lines vertically when all lines are same size?

ASSISTANT [2026-02-12 14:35:50]: In Vectric Aspire, you can evenly space text lines vertically using two primary methods: the manual interactive method or the automated alignment method.

### Method 1: Automated Alignment (Recommended for Precision)
This is the most accurate way to ensure the vertical gap between every line is identical.

1.  **Break the Text Block**: Right-click on your text block and select **Break Text Block into Lines**. This converts your single multi-line text object into individual, separate lines of text.
2.  **Select All Lines**: Click and drag a selection box around all the lines you want to space, or hold `Shift` and click each one.
3.  **Open Alignment Tools**: Click on the **Align Selected Objects** icon in the "Transform Objects" section of the Design tab.
4.  **Space Vertically**: At the bottom of the Alignment menu, look for the **Space Selection** section. Click the **Vertical** icon (it looks like three horizontal bars with arrows between them). This will instantly adjust the lines so the vertical distance between them is perfectly even.
5.  **Group (Optional)**: Once spaced, you can press `G` on your keyboard to group them back together so they move as one unit again.

### Method 2: Interactive Manual Spacing
If you prefer to eyeball the spacing or make quick adjustments without breaking the text apart, you can use the **Edit Text** tool.

1.  **Select the Tool**: Click the **Edit Text** icon (the "T" with a cursor) or press `T` while the text is selected.
2.  **Position the Cursor**: Hover your mouse in the space between two lines of text. The cursor will change to a vertical line with two arrows pointing up and down.
3.  **Adjust Spacing**:
    *   **Click**: Moves the lines closer together.
    *   **Shift + Click**: Moves the lines further apart.
    *   **Ctrl + Click**: Moves the lines in larger increments.
    *   **Alt + Click**: Applies the spacing change to **all** lines in the text block simultaneously, which is useful for keeping everything uniform.

For more detailed technical steps, you can refer to the [Vectric Aspire Documentation](https://docs.vectric.com/docs/V12.0/Aspire/ENU/Help/form/Text%20Selection/index.html) or follow this guide on [Spacing Text Lines Evenly](https://www.learnyourcnc.com/blog/space-text-lines-evenly).

USER [2026-02-12 15:04:17]: Using T selects "Set Size" not text

ASSISTANT [2026-02-12 15:04:23]: In Vectric Aspire, the keyboard shortcut `T` is indeed assigned to the **Set Size** tool. To enter the interactive text editing mode where you can adjust line spacing, you should use the following steps:

### Correct Shortcut and Tool
The shortcut for the **Draw Text** tool is actually **`F9`** (to center) or simply clicking the **Draw Text** (capital 'T' icon) or **Edit Text** (the 'T' with a cursor icon) in the "Create Vectors" section.

#### To adjust spacing once the tool is active:
1.  Select your text and click the **Edit Text** icon (the one that looks like a 'T' with a small cursor next to it).
2.  Move your mouse cursor into the gap between the lines of text. The cursor will change to a vertical line with an up and down arrow.
3.  **Hold the `Alt` key** and click between any two lines. Using the `Alt` key while clicking will apply the spacing change to **every line** in that text block at once, ensuring they stay perfectly even.
    *   **Click**: Decreases spacing for all lines.
    *   **Shift + Click**: Increases spacing for all lines.

### Alternative: The "Break Apart" Method
If you want to use the automated alignment tools (which are often more precise than the manual clicking method), follow this sequence:
1.  Right-click the text and choose **Break Text Block into Lines**.
2.  Select all the individual lines.
3.  Open the **Align Selected Objects** menu (shortcut `F8`).
4.  Under the **Space Selection** section at the bottom, click the **Vertical** button.

This will calculate the exact center-to-center or gap-to-gap distance and make them perfectly uniform. You can find more details on these specific icons in the [Vectric Text Selection Guide](https://docs.vectric.com/docs/V12.0/Aspire/ENU/Help/form/Text%20Selection/index.html).

USER [2026-02-12 15:09:29]: F8 is components, i see no edit text or draw text, only create text

ASSISTANT [2026-02-12 15:09:35]: It sounds like you are looking at the **Modeling Tab** or using a different version's default shortcut layout. In Aspire, the "Create Text" tool is the one you need to use for both creating and editing.

Here is how to find the tools and space your lines correctly without relying on those specific shortcuts:

### 1. Find the "Edit Text" Mode
In the **Drawing Tab** (the tab with the house icon), look under the **Create Vectors** section.
*   The icon for **Create Text** is a large capital **"T"**.
*   The icon for **Edit Text / Selection** is a capital **"T" with a small mouse cursor** next to it. 
*   If you cannot see these, make sure you haven't accidentally switched to the "Modeling" tab at the bottom of the left-hand pane. Click the **Drawing** tab to return to the vector tools.

### 2. The "Alt" Trick for Even Spacing
Once you have clicked the **Edit Text** icon and then clicked on your text:
1.  Move your mouse into the empty space between two lines of text.
2.  Your cursor will change to a vertical line with an up/down arrow.
3.  **Hold the `Alt` key** on your keyboard.
4.  **Click the Left Mouse Button** to tighten the space between **all** lines evenly.
5.  **Hold `Shift` + `Alt` and Click** to increase the space between **all** lines evenly.
*Using the `Alt` key is the "secret" to making the adjustment apply to the whole block rather than just the two lines your cursor is between.*

### 3. Using the Alignment Menu (No Shortcut)
Since your `F8` is mapped to Components, you can open the alignment tools manually:
1.  Right-click your text and select **Break Text Block into Lines**.
2.  Select all the lines of text.
3.  In the **Drawing Tab**, under the **Transform Objects** section (the second group of icons), click the icon that looks like a **box with lines pointing to the center** (Align Selected Objects).
4.  At the very bottom of that pop-up menu, look for **Space Selection**.
5.  Click the **Vertical** icon (three horizontal bars with a vertical arrow).

This will force every line to have the exact same vertical gap. You can see a visual of these icons in the [Vectric Alignment Guide](https://docs.vectric.com/docs/V12.0/Aspire/ENU/Help/form/Alignment%20Tools/index.html).

USER [2026-02-12 15:14:47]: This is what I see

ASSISTANT [2026-02-12 15:15:03]: Thank you for the screenshot; that makes it much clearer. You are using **Aspire 12.5**, and your interface is currently set to the **Design** tab.

To evenly space those lines of text vertically, follow these exact steps based on the icons visible in your image:

### Step 1: Break the Text into Individual Lines
Since your lines are currently different fonts and likely separate objects (or one large block), you need to make sure they are individual items first.
1.  Select all the text on your screen.
2.  **Right-click** on the text and select **Break Text Block into Lines**. (If they are already separate lines, you can skip this).

### Step 2: Use the Alignment Tool
Look at the left-hand menu under the section labeled **Align Objects**.
1.  Select all the lines of text you want to space out.
2.  Click the **very first icon** in the **Align Objects** section (it looks like a box with internal alignment lines). This opens the **Align Selected Objects** menu.
3.  Look at the very bottom of that new pop-up menu for a section called **Space Selection**.
4.  Click the icon that shows **three horizontal bars with a vertical arrow** between them. 
    *   This will look at the top-most line and the bottom-most line and perfectly distribute all the lines in between so the gaps are identical.

### Step 3: The "Edit Text" Icon Location
If you want to do it manually using the "Alt" trick I mentioned before, look at your **Create Vectors** section (the second group of icons from the top).
*   The **Create Text** icon is the large **"A"**.
*   The **Edit Text / Spacing** icon is the one immediately to the right of the "A"—it looks like a **lowercase "abc" with a cursor**. 
*   Click that **"abc"** icon, then click your text. Now, when you hover between lines, your cursor will change to the spacing tool, allowing you to use **Alt + Click** to adjust all lines at once.

**Note on your Toolpaths:** I see you have a very organized toolpath list on the right. Once you space these lines out, remember to click **Recalculate All Toolpaths** (the icon with the two green arrows in the Toolpath Operations section) to ensure your engraving lines move to the new positions.

USER [2026-02-12 15:21:32]: There is no cursor on the icon nect to the

… [2555 chars omitted — full transcript in /home/davec/data/abacus-export/normalized/markdown/15ae35c440.md] …

are all highlighted (dotted purple lines).
2.  **Open Alignment**: In your left-hand sidebar, look at the **Align Objects** section. Click the **first icon** in that row (the square with lines inside).
3.  **Find the Spacing Icon**: A new menu will pop up. Look at the very bottom section titled **Space Selection**.
4.  **Click Vertical Spacing**: Click the icon that looks like **three horizontal bars with a vertical arrow** between them.
    *   **Note**: This tool works by keeping your top line and bottom line exactly where they are and moving everything in between to create equal gaps. If you want more or less space overall, move your bottom-most line up or down first, select everything again, and hit that button.

### Why the "A" icon isn't working for you:
In Aspire, a "Text Block" is a single object that can contain multiple lines. Because your lines are different fonts, they are almost certainly **separate objects**. The "A" tool can only manage the internal spacing of one object. 

### If you want to use the "A" tool in the future:
You would have to write all those lines inside a single text box (by hitting Enter between lines). However, since you are using different fonts for every line, the **Alignment Tool** method described above is actually the "correct" professional workflow for your specific project.

**Pro Tip:** After you get them spaced perfectly, press **`Ctrl + G`** to group them. This way, they stay perfectly spaced even if you move them around the plaque.
