---
id: image-ratios
title: Image Ratios
category: visual
order: 44
---
## Rule
<p>Images with mixed proportions make a grid look unfinished, however good each picture is. Decide the ratio by role, not by file.</p>
<p><strong>1. Few ratios, one per role:</strong> for example 1:1 for people and products, 4:3 for cards, 16:9 for video and wide covers. <strong>2. Let CSS reserve the space:</strong> set <code class="tok">aspect-ratio</code> (or width and height on the image), so nothing jumps while pictures load. <strong>3. Crop, never stretch:</strong> <code class="tok">object-fit: cover</code> fills the box without distorting. <strong>4. Design for the tightest crop:</strong> going from 16:9 to 1:1 loses about 44% of the width, so keep the subject well inside the centre, or set the focal point with <code class="tok">object-position</code>.</p>
<p>Cover is for photos. A logo, a chart, a screenshot or a document needs all of its edges, so use <code class="tok">object-fit: contain</code> on a quiet background.</p>
## Do
- One ratio per role across the whole product
- Space reserved before the image loads
- Photos cropped with cover, logos and charts shown whole with contain
- The subject checked in the tightest crop
## Avoid
- Mixed ratios in one row of cards
- A stretched or squashed image
- Text baked into a picture that will be cropped
## Code: CSS
<pre><code>.avatar img { aspect-ratio: 1; }
.card img { aspect-ratio: 4 / 3; }
.cover img { aspect-ratio: 16 / 9; }
.avatar img, .card img, .cover img { width: 100%; height: auto; object-fit: cover; object-position: var(--focus, 50% 50%); }
.logo img { width: 100%; height: 100%; object-fit: contain; }</code></pre>
