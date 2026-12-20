---
id: toast
title: Toast Notifications
category: feedback
order: 7
---
## Rule
<p>Position toasts deliberately (bottom-right on desktop, a top-edge banner on mobile) and never dead-centre over active content, where they block exactly what someone is trying to look at. Match the dismiss timing to severity: a routine confirmation clears in a few seconds, a warning holds longer or waits for a manual dismiss. Cap the visible stack at three and pause the auto-dismiss timer on hover so a toast doesn&rsquo;t vanish mid-read, and always pair colour with an icon; colour alone is the same accessibility failure it is everywhere else in this document. The right confirmation still depends on what just happened. An inline edit gets a quiet green flash plus a checkmark on the field itself for about 1.5 seconds, no toast needed. A form submit that keeps someone on the same page gets a toast plus a visible change in the data they're looking at. A form submit that navigates somewhere new shows the confirmation as context on the destination itself, &ldquo;Created John Smith&rdquo; at the top of his new record, rather than a toast that's already gone by the time the new page renders. A batch action gets a plain summary count, &ldquo;Suspended 12 users&rdquo;, not a silent redirect that leaves someone guessing whether it worked.</p>
<p><strong>Timing, controls and type markers.</strong> Info and success toasts stay about 4 seconds, warnings about 7, and an error toast never dismisses itself: it waits until the person acknowledges it, because an error that leaves on its own takes the fix with it. Every toast has a visible close button, and on touch screens it can also be swiped away. Mark the type with an icon plus a coloured left border of about 3 to 4px, not a background tint alone, which fades in dark mode and says little to a colour-blind reader. When a toast enters or leaves, the others in the stack slide to their new places on a short spring (about 300ms, little or no overshoot) instead of jumping; under reduced motion they move without it.</p>
<p><strong>Long enough to read.</strong> Four seconds is the floor, not the answer: add one second for every ten words, so a 20-word message stays six seconds. Pause the timer while the pointer is over the toast, and also while the browser tab is hidden. If someone switches tabs, a running timer expires the message before they come back, so stop it when the page is hidden and carry on from the time left when they return.</p>
<p><strong>One spot for the whole app.</strong> Pick one position and use it everywhere, and never let a toast sit on top of the primary button, where it hides the next thing someone wants to click. Stack three at most, newest in front with the older ones tucked behind it; a column of ten toasts is a log, and nobody reads a log. When the same message fires again, update the toast already on screen and add a count (Saved &times;3) instead of stacking a copy.</p>
<p><strong>Undo, errors and screen readers.</strong> A delete that can be reversed gets an Undo button inside the toast, with five to eight seconds to use it. An error that blocks the person never goes in a toast: it stays inline next to the field that failed and says what is wrong (Card number is one digit short). Give the toast container <code class="tok">role="status"</code> so a screen reader announces the message politely and focus stays where the person was working.</p>
## Do
- Cap the stack at 3, pause on hover
- Confirmation matches the action: inline flash, toast, destination context, or a batch summary count
- About 4s for info, about 7s for warnings, errors until acknowledged
- A close button on every toast, and swipe to dismiss on touch
- Icon plus a coloured left border to mark the type; the stack slides on a short spring
- 4 seconds plus 1 second for every 10 words
- The timer pauses on hover and while the tab is hidden
- One position across the whole app, clear of the primary button
- Undo inside the toast for a reversible delete, for 5 to 8 seconds
- A repeated message updates the toast and adds a count
- <code class="tok">role="status"</code> on the container, so focus never moves
## Avoid
- An error toast that dismisses itself
- Colour-only type signalling, no icon
- Silent success, leaving someone to guess whether it actually worked
- A blocking error in a toast; keep it inline by the field
- A toast that covers the button someone needs next
- Ten toasts in a column
## Extra: variant-note
<div class="variant-note"><b>Variants held here.</b> <strong>Phone position.</strong> Variant A: a top-edge banner. Use when: the app has a bottom tab bar or the keyboard is often open. Variant B: bottom centre. Use when: the bottom of the screen is free and the primary button is not down there. <strong>Type marker.</strong> Variant A: an icon plus a coloured left border. Use when: several types of toast can be on screen together. Variant B: the icon alone, with no coloured edge. Use when: the page already has callouts with coloured left borders, which have become a common generated look (The AI Pile-Up, AI Slop entry 10). Both kept on purpose.</div>
## Code: JS
<pre><code><span class="kw">const</span> queue = [];
<span class="kw">function</span> <span class="fn">pushToast</span>(toast) {
  queue.push({ ...toast, id: crypto.randomUUID() });
  <span class="kw">if</span> (queue.length > <span class="num">3</span>) queue.shift(); <span class="cm">// stack capped at 3</span>
  render();
}

toastEl.addEventListener(<span class="str">'mouseenter'</span>, () => clearTimeout(toastEl._timer)); <span class="cm">// pause on hover</span>
toastEl.addEventListener(<span class="str">'mouseleave'</span>, () => {
  toastEl._timer = setTimeout(() => dismiss(toastEl), toastEl.dataset.severity === <span class="str">'warning'</span> ? <span class="num">7000</span> : <span class="num">4000</span>);
});</code></pre>
## Code: JS + CSS: durations, close and stack motion
<pre><code><span class="kw">const</span> DURATION = { info: <span class="num">4000</span>, success: <span class="num">4000</span>, warning: <span class="num">7000</span>, error: <span class="kw">null</span> }; <span class="cm">// null = stays until acknowledged</span>
<span class="kw">const</span> ms = DURATION[toast.type];
<span class="kw">if</span> (ms) toastEl._timer = setTimeout(() => dismiss(toastEl), ms);
toastEl.querySelector(<span class="str">'.toast-close'</span>).onclick = () => dismiss(toastEl); <span class="cm">// every toast, every type</span>

.toast { border-left: 4px solid var(--type-colour); } <span class="cm">/* plus the type icon, never tint alone */</span>
.toast-stack > * { transition: transform 300ms cubic-bezier(0.22, 1, 0.36, 1); } <span class="cm">/* the stack slides, never jumps */</span>
@media (prefers-reduced-motion: reduce) { .toast-stack > * { transition: none; } }</code></pre>
## Code: JS + HTML: reading time, hidden tab, repeats
<pre><code><span class="cm">&lt;!-- in the page from the start, so the first message is announced --&gt;</span>
&lt;div class="toast-stack" role="status"&gt;&lt;/div&gt;

<span class="kw">const</span> words = (s) =&gt; s.trim().split(/\s+/).length;
<span class="kw">const</span> readingTime = (msg) =&gt; <span class="num">4000</span> + Math.floor(words(msg) / <span class="num">10</span>) * <span class="num">1000</span>; <span class="cm">// 4s + 1s per 10 words</span>

<span class="kw">function</span> <span class="fn">pause</span>(t) {
  <span class="kw">if</span> (!t.timer) <span class="kw">return</span>;
  clearTimeout(t.timer); t.timer = <span class="kw">null</span>;
  t.left -= Date.now() - t.startedAt;
}
<span class="kw">function</span> <span class="fn">resume</span>(t) {
  <span class="kw">if</span> (t.timer) <span class="kw">return</span>;
  t.startedAt = Date.now();
  t.timer = setTimeout(() =&gt; dismiss(t), t.left);
}
document.addEventListener(<span class="str">'visibilitychange'</span>, () =&gt; toasts.forEach(document.hidden ? pause : resume));

<span class="kw">const</span> same = toasts.find((t) =&gt; t.message === message);
<span class="kw">if</span> (same) { same.count += <span class="num">1</span>; pause(same); same.left = readingTime(message); resume(same); } <span class="cm">// Saved x3, never a second copy</span></code></pre>
