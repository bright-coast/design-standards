---
id: scanning-patterns
title: Scanning Patterns
category: visual
order: 23
---
## Rule
<p>Four scanning shapes cover almost every screen type, and mixing more than one on a single screen destroys scannability rather than adding polish. <strong>F-pattern</strong> suits text-heavy content: article lists, search results, inboxes, log views. Most important information sits top-left, with a horizontal scan across the top, a shorter secondary scan partway down, then a vertical scan down the left edge; headings have to actually carry visual weight for this to hold. <strong>Z-pattern</strong> suits marketing pages and single-screen UIs with few elements: landing pages, modals, empty states. Logo or identity sits top-left, primary action top-right, a diagonal scan runs through the middle, and the call-to-action lands bottom-right. <strong>Layer-cake</strong> fits dashboards: stacked horizontal sections that each scan independently, a KPI summary at the top, drill-down sections in priority order in the middle, secondary data and support links at the bottom. <strong>Spotlight</strong> fits detail pages: one subject identified prominently (avatar, name, status), actions for that subject grouped right next to its identity, related data below in collapsible sections. Pick the one that matches the content before laying anything out, not after the fact.</p>
<p><strong>Writing for the F.</strong> Eye tracking of people reading web pages found two sweeps across the top and then one down the left side, and about 69% of viewing time on the left half of the page. So put the key message in the first two lines, because the second sweep is already shorter. Start every heading with its two most informative words, since lower down only the left edge gets read. Put secondary content on the right. A heading or a visual every three to four paragraphs starts a new sweep. The F shape is what people do with plain walls of text: clear headings and lists change it for the better. In a right-to-left language, mirror it.</p>
## Do
- One scanning pattern per screen, chosen before layout starts
- F-pattern headings visually distinct enough to actually carry the scan
- The key message in the first two lines
- Headings that start with their two most informative words
- A heading or visual every three to four paragraphs
## Avoid
- Two patterns fighting on one screen, e.g. a Z-pattern hero glued straight onto an F-pattern list with no visual break
- The key message halfway down a wall of text
## Code: Notes
<pre><code><span class="cm">// pick one per screen, based on content type. not a CSS pattern, a layout decision</span>
<span class="kw">const</span> SCAN_PATTERN_BY_CONTENT = {
  <span class="str">'article list, search results, inbox, logs'</span>: <span class="str">'F'</span>,
  <span class="str">'landing page, modal, empty state, confirmation'</span>: <span class="str">'Z'</span>,
  <span class="str">'dashboard'</span>: <span class="str">'layer-cake'</span>,
  <span class="str">'detail page (one subject + its actions + related data)'</span>: <span class="str">'spotlight'</span>,
};</code></pre>
