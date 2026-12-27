---
id: search-system
title: Search Experience System
category: interaction
order: 19
---
## Rule
<p>Placeholder copy is the first onboarding moment: &ldquo;Search&rdquo; tells someone nothing, &ldquo;Search by name, SKU, or brand&rdquo; tells them everything they can look for. An empty field isn&rsquo;t actually empty: load recent searches the moment the bar gets focus so one tap refills it. Rank autocomplete by clicks rather than alphabet and tag each suggestion with a category badge, keep the whole flow keyboard-driven, and treat a zero-results screen as a recovery moment (popular searches, category jumps) rather than a dead end.</p>
<p><strong>Search first on lookup pages.</strong> On a list page people open to find one record (a customer, an order, an invoice), search is the primary action: the widest, most prominent control at the top, ahead of filters and ahead of Create. Keep autocomplete to a few strong suggestions, about five, rather than ten; past that, people start reading instead of picking.</p>
<p><strong>Search on a phone.</strong> Tapping the search bar opens a full-screen sheet with the field focused, the keyboard up, recent searches and suggested options listed underneath, and a clear way back. An inline dropdown squeezed between the keyboard and the top of the screen leaves room for two suggestions at most. On the results screen, the main view switch (map and list, for example) floats as one pill near the bottom, inside thumb reach and above the safe area, never as tabs at the top.</p>
<p><strong>Make the field look like search.</strong> A search box that looks like an email field does not get found. Put a magnifier icon on the left, inside the field, because people spot the shape before they read. The placeholder says what can be searched (Invoices, people, files), never just Search. Show the shortcut on the right (Cmd+K or /) and make it work from anywhere on the page. Show results while typing, after a pause of 150 to 200ms, and highlight the letters that matched. A clear button appears once there is text. <strong>Escape works in two steps:</strong> the first press clears the text, the second closes the results. A placeholder is not a name, so the field still needs a label for screen readers.</p>
## Do
- Recent searches surfaced the moment the bar gets focus
- Zero-result screens offer a real recovery path
- Search as the most prominent control on a page people open to find one record
- On a phone, a full-screen focused search sheet with recent searches, and a floating view switch in the thumb zone
- A magnifier on the left and a placeholder that names what is searchable
- Results after a 150 to 200ms pause, with matches highlighted
- Escape clears first, then closes
## Avoid
- A bare &ldquo;No matches&rdquo; dead end
- Ten autocomplete suggestions where five strong ones would do
- A bare Search placeholder in a box that looks like any other field
## Code: JS
<pre><code>searchInput.addEventListener(<span class="str">'focus'</span>, () => {
  <span class="kw">if</span> (!searchInput.value) showResults(getRecentSearches()); <span class="cm">// not actually empty</span>
});

searchInput.addEventListener(<span class="str">'keydown'</span>, (e) => {
  <span class="kw">if</span> (e.key === <span class="str">'ArrowDown'</span>) moveHighlight(<span class="num">1</span>);
  <span class="kw">if</span> (e.key === <span class="str">'ArrowUp'</span>) moveHighlight(-<span class="num">1</span>);
  <span class="kw">if</span> (e.key === <span class="str">'Enter'</span>) selectHighlighted();
  <span class="kw">if</span> (e.key === <span class="str">'Escape'</span>) closeResults();
});

<span class="kw">function</span> <span class="fn">renderResults</span>(results, query) {
  <span class="kw">if</span> (results.length === <span class="num">0</span>) {
    <span class="kw">return</span> renderZeroState({ popular: getPopularSearches(), query }); <span class="cm">// recovery, not a dead end</span>
  }
  render(results.sort((a, b) => b.clickCount - a.clickCount)); <span class="cm">// ranked by usage, not A-Z</span>
}</code></pre>
