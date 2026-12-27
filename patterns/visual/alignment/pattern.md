---
id: alignment
title: Alignment: Few Edges, Shared
category: visual
order: 40
---
## Rule
<p>Every block draws an invisible vertical line down its left side. When a screen has five blocks and five of those lines, it looks broken even though each block is fine. Alignment is mostly the work of removing lines.</p>
<p><strong>Five checks.</strong> <strong>1. Count the left edges:</strong> one main edge per screen, and two or three in total at most. <strong>2. Nearly aligned is the worst case:</strong> a gap of 1 to 4px between two edges reads as a mistake, so either align them exactly or offset by 16px or more. <strong>3. Use the 8px grid for edges:</strong> insets of 16, 24 and 32 line up by themselves. <strong>4. Text aligns left, numbers align right,</strong> which covers almost every table column. <strong>5. Nothing stands alone:</strong> every element shares an edge with at least one other, because something aligned with nothing looks dropped there.</p>
<p>Optical nudges of 1 or 2px, for a round icon or a play triangle, are not a breach of the second check: they exist to make edges look aligned (<a href="#lp-optical-corrections">Optical Corrections</a>).</p>
## Do
- One main left edge, two or three edges in total
- Edges that match exactly, or differ by 16px or more
- Insets of 16, 24 or 32
- Text left, numbers right
- Every element sharing an edge with another
## Avoid
- Two edges 1 to 4px apart
- An element lined up with nothing else on the screen
## Code: CSS
<pre><code>.screen { --inset: 24px; padding-inline: var(--inset); } <span class="cm">/* one main edge, set once on the parent */</span>
.screen > * { margin-inline: 0; } <span class="cm">/* blocks never add their own offset */</span>
.nested { padding-inline-start: 16px; } <span class="cm">/* a second edge is a clear step, never 2 or 3px */</span>
td { text-align: start; }
td.num { text-align: end; font-variant-numeric: tabular-nums; }</code></pre>
