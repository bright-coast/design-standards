---
id: optimistic-ui
title: Optimistic UI
category: feedback
order: 5
---
## Rule
<p>Update the interface the instant someone acts, sync the real request in the background, and roll back cleanly if it fails. The perceived latency drops to zero even though the network call still takes its normal time. This is reserved for reversible, low-stakes actions where a rollback costs nothing (a like, a follow, an inline edit); trust the success case and design failure as the rare exception rather than the default assumption. Never apply it to a payment or anything else unsafe to silently reverse.</p>
<p><strong>A rollback is never silent.</strong> When the request fails, put the old state back and say so in the same place, with a way to try again: Could not save this post. Retry. A save, a bookmark or a follow that quietly undoes itself later leaves the person believing something that is no longer true, and they find out only when the thing they saved is gone. If they may already have moved on to another screen, tell them where they are now, not on the screen they left.</p>
<p><strong>While it is on its way.</strong> The screen changes in the first frame, then the request goes out. Something newly created shows at about 60% opacity until the server confirms it: easy to ignore, clear enough to notice if it sticks. Retry quietly in the background, and queue what people do while offline. Only when the retries run out does the change roll back, with a short shake (skipped for reduced motion) and a message that says what failed. On a slow connection, a change that has not been confirmed after a few seconds should say so, and leaving the page with unsent changes should warn.</p>
## Do
- Reserved for reversible, low-stakes actions
- A failed request restores the old state and says so, with Retry
- New items at about 60% opacity until confirmed
- Quiet retries, and a queue for taps made offline
## Avoid
- Optimistic payments or anything unsafe to undo
- A real save that looks finished when it is still waiting
## Code: JS
<pre><code><span class="kw">async function</span> <span class="fn">optimisticUpdate</span>(id, nextState, apiCall) {
  <span class="kw">const</span> previous = getState(id);
  setState(id, nextState); <span class="cm">// applied instantly, before the request even starts</span>
  <span class="kw">try</span> {
    <span class="kw">await</span> apiCall();
  } <span class="kw">catch</span> {
    setState(id, previous); <span class="cm">// clean rollback, only reachable for reversible actions</span>
    notify({ severity: <span class="str">'low'</span>, message: <span class="str">'Update failed, reverted.'</span> });
  }
}</code></pre>
