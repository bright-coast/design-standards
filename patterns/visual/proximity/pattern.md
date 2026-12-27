---
id: proximity
title: Proximity Rule
category: visual
order: 14
---
## Rule
<p>Spacing alone is enough to group a UI without a single border or background colour. The trick is simply making the gap within a related group of elements noticeably smaller than the gap between separate groups. A label sitting 4px above its input and 24px above the next field group reads as belonging to that field, unambiguously, purely from the numbers. Equal spacing applied everywhere erases this signal entirely and forces someone to read labels carefully to figure out which field a stray line of helper text actually belongs to. Reach for the grouping signals in order: proximity first, since it&rsquo;s free and the strongest of the three; similarity second, matching colour/shape/size to imply the same category; a visible divider only once proximity and similarity together still aren&rsquo;t enough. A divider every 2-3 items is over-using the last resort, and nested cards inside cards is the sign to stop and regroup with spacing instead.</p>
<p><strong>The rule in numbers.</strong> Pick every gap from one scale (4, 8, 12, 16, 24, 32, 48, 64) and use about three of them on one screen: tight, default and section, for example 8, 16 and 32. A label sits about 8px from its own field and 24px from the field above. A section heading gets at least twice as much space above as below. A caption sits closer to its photo than to the next paragraph, at half the gap or less. On a wide row, keep a label and its value within about 600px of each other. A form&rsquo;s button goes 16 to 24px under the last field; pinned in a far corner, it belongs to nothing. Let the parent own the spacing with <code class="tok">gap</code>, one value per role.</p>
<p><strong>Leave room to start.</strong> A screen with every pixel filled gives the eye nowhere to begin. As a guide, leave 30 to 50% of a screen empty on a page people read or decide on, and give the most important element at least twice the room of anything else. When you run out of space, remove one element before you shrink the gaps. Dense tools such as tables and dashboards sit below that range on purpose.</p>
## Do
- Tight related fields, wider section breaks
- Proximity, then similarity, then a divider, in that order
- Every gap from one scale, about three values per screen
- A button 16 to 24px under the last field
- One element removed before any gap is shrunk
## Avoid
- Equal spacing everywhere, erasing hierarchy
- Cards nested inside cards instead of just regrouping with space
- One-off gaps such as 13, 15 or 19px
- A label the same distance from two fields
## Code: CSS
<pre><code>.form-section { display: flex; flex-direction: column; gap: 24px; } <span class="cm">/* between groups: wide */</span>
.field-group { display: flex; flex-direction: column; gap: 4px; }    <span class="cm">/* within a group: tight */</span>
.field-group label { font-size: 13px; }
.field-group .helper-text { font-size: 12px; color: var(--text-muted); margin-top: 2px; } <span class="cm">/* tightest, clearly this field's */</span></code></pre>
