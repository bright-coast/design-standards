---
id: team-members-page
title: Team Members Page
category: forms
order: 21
---
## Rule
<p>A members page quietly costs money when it hides things: an invite that expired a week ago, a seat limit people only meet when they hit it, a paid seat nobody has opened in three months.</p>
<p><strong>Seven parts.</strong> <strong>1. Pending invites in their own section,</strong> with their age and a Resend button; mixed into the members table, they look like people who already joined. <strong>2. Seats beside the Invite button</strong> (8 of 10 seats), so the limit is seen before it is reached. <strong>3. One line per role</strong> in the dropdown saying what it can do, such as who sees billing and who can delete the workspace; Admin and Member mean nothing alone. <strong>4. Last active in relative time,</strong> so a seat unused for three months stands out. <strong>5. Remove lives in the row menu,</strong> never as a button on every line, and its confirmation says what happens to that person&rsquo;s projects. <strong>6. Invites expire,</strong> commonly after seven days, and the row shows when. <strong>7. The last owner cannot be demoted or removed:</strong> disable the control and say why, so they transfer ownership first.</p>
<p>When invites are waiting, put that section above the members or show its count beside the page title. At the bottom of a long table nobody finds it. The per-document version of these rules is <a href="#lp-share-dialog">Share Dialog</a>.</p>
## Do
- Pending invites separate, with age, expiry and Resend
- Seat count next to Invite
- One plain line per role
- Relative last active, with the full date on hover
- Remove in the row menu, with a confirmation that says what happens to their work
## Avoid
- Expired invites with no way to send them again
- A seat limit that first appears as an error
- A way to leave a workspace with no owner
## Code: HTML
<pre><code>&lt;header&gt;
  &lt;h1&gt;Members&lt;/h1&gt;
  &lt;p&gt;8 of 10 seats used&lt;/p&gt; &lt;button&gt;Invite&lt;/button&gt;
&lt;/header&gt;
&lt;section&gt;&lt;h2&gt;Pending invites (1)&lt;/h2&gt; ... Sent 6 days ago, expires tomorrow &lt;button&gt;Resend&lt;/button&gt;&lt;/section&gt;

&lt;select aria-describedby="owner-note" disabled&gt;&lt;option&gt;Owner&lt;/option&gt;&lt;/select&gt;
&lt;p id="owner-note"&gt;Every workspace needs an owner. Transfer ownership first.&lt;/p&gt;</code></pre>
