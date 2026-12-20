---
id: design-system-kit
title: Design System Kit
category: visual
order: 6
---
## Rule
<p>Semantic tokens like <code class="tok">--brand</code> or <code class="tok">--error</code> survive a rebrand or a dark-mode pass because the name describes the role, not the literal colour behind it; hardcoded hex scattered across components has to be found and changed one at a time. Build a numbered colour scale (50 through 900) for every hue rather than a handful of arbitrary shades, and a 4px spacing scale so every gap in the product traces back to one shared rhythm. Define components as combinations of variant/size/state rather than one-off classes per screen.</p>
<p><strong>Start from real components, not from one prompt.</strong> Interfaces generated as loose HTML invent new spacing, type and states on every screen. Give the generator a component library to arrange instead, and choose how much is already decided. An unstyled, accessible library (Base UI, for example) brings behaviour and keyboard support and leaves the look to you. A styled starter (shadcn/ui, for example) brings a sensible default look as well. A heavily styled effects library suits one marketing section, never a whole product. Whichever you pick, put the project&rsquo;s own tokens on it before the second screen, because an untouched default theme is its own generic look.</p>
## Do
- Numbered colour scale + 4px spacing scale
- A component library chosen before the first generated screen, carrying the project&rsquo;s own tokens
## Avoid
- Hardcoded hex and eyeballed gaps
- A component kit shipped with its default theme untouched
## Extra: variant-note
<div class="variant-note"><b>8px unit versus 4px steps, two variants.</b> Variant A: a 4px scale (4, 8, 12, 16, 24), as above. Use when: dense product UI such as tables, forms and toolbars, where 12px and other in-between steps are needed. Variant B: one 8px unit and only its multiples (8, 16, 24, 32, 48). Use when: marketing pages and roomier layouts, where fewer, bigger steps keep the rhythm obvious. Either way, 4px is reserved for small adjustments inside a component, never between sections. Both kept on purpose.</div>
## Code: CSS
<pre><code>:root {
  --blue-50: #EFF2FB; --blue-500: #3B5BDB; --blue-900: #0F1B3E; <span class="cm">/* numbered scale, not one-off hex */</span>
  --space-1: 4px; --space-2: 8px; --space-3: 12px; --space-4: 16px; --space-6: 24px; <span class="cm">/* 4px rhythm */</span>
  --brand: var(--blue-500); --error: #C0392B; --success: #27AE60; <span class="cm">/* semantic layer on top */</span>
}
<span class="cm">/* component = variant + size + state, not a new class per screen */</span>
.btn[data-variant=<span class="str">"primary"</span>][data-size=<span class="str">"md"</span>] { background: var(--brand); padding: var(--space-2) var(--space-4); }
.btn[data-variant=<span class="str">"primary"</span>]:disabled { background: var(--blue-50); color: var(--blue-500); }</code></pre>
