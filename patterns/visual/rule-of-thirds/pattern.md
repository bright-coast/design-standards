---
id: rule-of-thirds
title: The Rule of Thirds
category: visual
order: 42
---
## Rule
<p>A horizon through the exact middle cuts an image into two equal halves and neither one wins. Split the frame three by three and put the subject on one of the four points where the lines cross.</p>
<p><strong>On a screen.</strong> Split a layout one third to two thirds instead of 50/50, because the unequal split says which side matters. Place horizons, image edges and dividers at a third of the height, never at half. Put a face or a product on a vertical third, with the open two thirds on the side it faces, so it looks into the page and toward the text. <strong>The exception:</strong> a single symmetric object belongs in the centre. Thirds are a convention that helps, not a law.</p>
## Do
- The subject on a crossing point of a three by three grid
- A 1/3 and 2/3 split when one side matters more
- Open space on the side a face or product looks toward
- One symmetric object left in the centre
## Avoid
- A horizon or divider at exactly half the height
- A person looking out of the page, away from the headline
## Extra: variant-note
<div class="variant-note"><b>Thirds or the golden ratio, two variants.</b> Variant A: a 33/67 split. Use when: composing images and heroes, or when the columns must sit on a 12-column grid (4 and 8). Variant B: a 38/62 split (<a href="#lp-golden-ratio">Golden Ratio</a>). Use when: a text column and a side column feel too far apart at 33/67. Both kept on purpose; equal comparisons, such as two plans side by side, still get 50/50.</div>
## Code: CSS
<pre><code>.hero { display: grid; grid-template-columns: 1fr 2fr; } <span class="cm">/* the wide side is the one that matters */</span>
@media (max-width: 640px) { .hero { grid-template-columns: 1fr; } }
.hero img { object-fit: cover; object-position: 33% 33%; } <span class="cm">/* keep the subject on a third when the crop changes */</span></code></pre>
