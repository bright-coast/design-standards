---
id: click-target-sizing
title: Click Target Sizing
category: interaction
order: 25
---
## Rule
<p>Touch and accessibility both want generous room to land a tap, and the numbers are specific rather than a vague instruction to &ldquo;make it bigger&rdquo;. A button clears 44 by 44 pixels end to end, the iOS and WCAG AAA floor, even when the visual icon sitting inside it is smaller; the touch zone is what counts, not the glyph. A form field's tap target holds at least 48 pixels of height. Two adjacent buttons keep at least 8 pixels of gap between their edges, tight enough to read as a group, wide enough that a thumb doesn't land on the wrong one. A text link inside a paragraph can size naturally with the surrounding copy, but stays visually isolated from any other link sitting right next to it. Anywhere a control's visual size falls under 44 by 44, pad the invisible touch zone out to that floor instead of shrinking the rule to fit the design.</p>
<p><strong>The minimums by platform.</strong> 44 by 44 points on iOS, 48 by 48dp on Android, and on the web at least 24 by 24 CSS pixels at WCAG 2.2 level AA, which is a floor and not a goal. Grow the hit area with padding, not by enlarging the icon: a 20px icon with 12px on every side makes 44. Hit areas never overlap, so when two small buttons sit close together, the invisible areas are trimmed to meet with space between them.</p>
## Do
- 44&times;44px minimum touch zone on every button and icon button, icon size aside
- 48px minimum height on a form field's tap target
- Padding that brings a 20px icon up to 44px
- Hit areas that never overlap
## Avoid
- Two adjacent buttons with less than 8px between their edges
- Treating the 24px legal minimum as the target size
## Extra: variant-note
<div class="variant-note"><b>Variant B: a 44 by 44px minimum touch zone (48px height for a form field).</b> Use when: the surface is touch-first, client-facing, or has to meet the iOS and WCAG AAA floor. The same 44px is repeated in Hover Trap. Variant A: tap targets of at least 36 to 40px. Use when: you are matching an existing dense product whose compact rows already ship 36px row actions. Both are kept on purpose.</div>
## Code: CSS
<pre><code>.icon-btn {
  width: 44px; height: 44px; <span class="cm">/* touch zone, independent of the icon's own size */</span>
  display: flex; align-items: center; justify-content: center;
}
.icon-btn svg { width: 18px; height: 18px; } <span class="cm">/* the icon can stay small; the target can't */</span>

.field input, .field select { min-height: 48px; }
.btn-row { display: flex; gap: 8px; } <span class="cm">/* 8px floor between adjacent targets */</span></code></pre>
