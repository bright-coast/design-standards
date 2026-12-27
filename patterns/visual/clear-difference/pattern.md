---
id: clear-difference
title: Same or Clearly Different
category: visual
order: 43
---
## Rule
<p>Two things that are almost the same look like a mistake. If two elements mean the same thing, make them identical. If they mean different things, make the difference obvious. A difference under about 10% reads as an error, not as a choice.</p>
<p><strong>What obvious means, in numbers.</strong> <strong>Text:</strong> a heading is at least 1.5 times its body text, 24 over 16, never 18 over 16. <strong>Greys:</strong> identical, or at least 15 points of lightness apart. <strong>Gaps:</strong> equal, or one is twice the other, never 12 next to 14. <strong>Levels:</strong> three or four clear levels per property (size, weight, colour, space) and nothing in between.</p>
<p>The same test finds old mistakes quickly: list every size, grey and gap on a screen, and look for pairs that nearly match.</p>
## Do
- Identical values for things that mean the same
- A main heading at least 1.5 times its body text
- Greys at least 15 points of lightness apart
- Three or four levels per property
## Avoid
- 18px headings over 16px body text
- A 12px gap next to a 14px gap
- Two greys that nobody can tell apart
## Extra: variant-note
<div class="variant-note"><b>How big a step between text levels, two variants.</b> Variant A: at least 1.5 times. Use when: a heading sits directly on its body text and has to lead it. Variant B: 1.25 times per step (<a href="#lp-typography-system">Typography as a System</a>). Use when: stepping between neighbouring levels of a full scale, with weight adding to the difference; skip a step for the heading of a block and you land at about 1.56 times. Both kept on purpose.</div>
## Code: CSS
<pre><code>:root {
  --text: 16px; --title: 24px; <span class="cm">/* 1.5 times, not 18px */</span>
  --gap: 12px; --gap-section: 24px; <span class="cm">/* twice, not 14px */</span>
  --ink: oklch(25% 0 0); --ink-2: oklch(45% 0 0); <span class="cm">/* 20 points apart; check 4.5:1 as well */</span>
}</code></pre>
