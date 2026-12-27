---
id: share-dialog
title: Share Dialog
category: interaction
order: 40
---
## Rule
<p>A share dialog looks like a small form, but it decides who can see something. Treat it as a security screen: one careless switch can make a private document public without anyone noticing.</p>
<p><strong>Five rules.</strong> <strong>1. Two sections, never one list:</strong> the people who were invited on top, access by link below. <strong>2. A role for every person</strong> (viewer, commenter, editor) in a dropdown on the row, with the owner&rsquo;s row locked so the last owner can never be removed. <strong>3. Copy link is the main button,</strong> because most sharing is a pasted link, not an email invitation. <strong>4. Pending invites have their own state:</strong> a dashed avatar, a Pending label and a Resend action, never a row that looks like a member. <strong>5. A public link looks different:</strong> when access changes to anyone with the link, the row turns amber and says in words who can open it.</p>
<p>Copying a link must never widen access by itself. Start link access on the most private setting, and say what the copied link does (Only invited people can open this link).</p>
## Do
- Invited people and link access in separate sections
- A role on every row, with the owner row locked
- Copy link as the main button
- Pending invites with a dashed avatar, a label and Resend
- An amber row that says who can open a public link
## Avoid
- Members, invites and link access mixed in one list
- A silent switch from private to public
- Colour as the only sign that a link is public
## Code: HTML + CSS
<pre><code>&lt;section aria-labelledby="people"&gt;...&lt;/section&gt;
&lt;section aria-labelledby="link"&gt;
  &lt;div class="link-access" data-access="public"&gt;
    &lt;p role="status"&gt;Anyone with the link can open this, including people outside Acme.&lt;/p&gt;
  &lt;/div&gt;
&lt;/section&gt;

.link-access[data-access="public"] { background: var(--warn-tint); border: 1px solid var(--warn); }
.avatar.is-pending { background: none; border: 1px dashed var(--ink-muted); }</code></pre>
