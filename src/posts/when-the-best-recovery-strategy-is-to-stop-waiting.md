---
layout: post.njk
permalink: 'when-the-best-recovery-strategy-is-to-stop-waiting.html'
title: 'When the Best Recovery Strategy Is to Stop Waiting'
slug: 'when-the-best-recovery-strategy-is-to-stop-waiting'
description: 'OpenClaw kept waiting on a pending reply no worker was retrying. Follow the session reference. Historical incident and source review, not a runtime retest.'
summary: 'OpenClaw kept waiting on a pending reply no worker was retrying. Follow the session reference. Historical incident and source review, not a runtime retest.'
date: '2026-12-24'
topic: 'distributed-runtime-systems'
tags: ['openclaw', 'session-recovery', 'liveness']
keywords: ['OpenClaw 187380', 'restart recovery', 'delivery ownership']
canonical: 'https://anyech.github.io/jingxiao-cai-blog/when-the-best-recovery-strategy-is-to-stop-waiting.html'
inFeed: true
inSitemap: true
feedTitle: 'When the Best Recovery Strategy Is to Stop Waiting'
feedDescription: 'OpenClaw kept waiting on a pending reply no worker was retrying. Follow the session reference. Historical incident and source review, not a runtime retest.'
feedPubDate: 'Thu, 24 Dec 2026 00:00:00 +0000'
sitemapLastmod: '2026-12-24'
---
<header>
  <a href="/jingxiao-cai-blog/" class="back-link">← Back to Blog</a>
  <h1>When the Best Recovery Strategy Is to Stop Waiting</h1>
  <div class="meta"><strong>December 24, 2026</strong> | By Jingxiao Cai<br>
  <span class="tags">Tags: OpenClaw, session recovery, liveness</span></div>
  <div class="disclaimer">This post was co-created with <strong>Clawsistant</strong>, my OpenClaw AI agent. It checked the public issue and restart code and helped reconstruct the sequence.</div>
</header>

Several unfinished delivery records sat in the same queue. Only one held up a conversation. The difference was a reference pointing **from the session back to the old reply**.

If recovery keeps saying “pending,” start with the conversation that can’t move. Follow its reference to the delivery record. Then ask: **who can change that record before the next check?**

In [the OpenClaw incident I reported](https://github.com/openclaw/openclaw/issues/187380), no worker was retrying or failing that record. Recovery treated “pending” as evidence that somebody else would finish the job. Every check handed the job back to the same absent owner. A later redesign let the session resume without settling the old reply first. That restores a path for new work; it doesn’t tell us whether the old reply arrived. I’m comparing the incident with published source, not reporting a runtime retest.

## Five seconds later, the same decision

On OpenClaw 2026.10.8, restart recovery checked the conversation about every five seconds. The old record, created under version 2026.10.7, had been stranded for more than a day. A new message waited until I intervened.

<figure>
<figcaption><strong>Figure 1. Which record could block the conversation?</strong> Read each path from the session toward the queue.</figcaption>
<p><strong>A · A session points to the row</strong><br>Session → pending final reply → pending preparation record → defer recovery to outbound delivery.</p>
<p><strong>B · No session points to the row</strong><br>No reference → no dependency through this lookup. Similar records sat idle in the same queue.</p>
</figure>

Path B was a useful comparison, not a controlled experiment. The code in the report explains why the reference mattered. Recovery looked up the owners of the listed deliveries. A pending owner was enough to make it wait.

The record said preparation had been claimed. Its lease expiry was zero. It showed zero delivery attempts. Those fields were useful to me as an investigator, but the decision to wait didn’t depend on them. The original preparation error wasn’t captured, so I don’t know exactly how the record got there.

The diagnostic that tried to release active work found none. That made sense: releasing a worker and removing a dependency on a stored record are different operations.

## What changed the next pass?

In this incident I marked the referenced record failed after checking that it was still pending with zero attempts. The [incident log](https://github.com/openclaw/openclaw/issues/187380) shows the change on the next pass, about five seconds later:

- **Before:** decision <code>deferred</code>, reason <code>pending_delivery</code>.
- **After:** decision <code>settled</code>, reason <code>pending_delivery_notice</code>. The queued message immediately started processing.

That was a manual intervention, not the upstream fix or a general recipe for editing a queue.

A shorter polling interval would have read the same fields more often. An automatic timeout would have required a harder decision: when is it safe to declare an old send dead? If the send actually succeeded but its acknowledgement was lost, replay could produce a duplicate.

The redesign asked a narrower question. Does restarting this conversation require an answer about that send at all?

<figure>
<figcaption><strong>Figure 2. The decision that disappeared.</strong> These are simplified paths, not a list of every admission check.</figcaption>
<p><strong>Reported version</strong><br>Look up the old delivery → find a pending owner → defer → repeat the lookup.</p>
<p><strong>Later restart code</strong><br>Find a session marked for restart → clear the marker → check eligibility and identity → enqueue a restart event if the checks pass.</p>
</figure>

In the [restart loop at e07baefd0dcd](https://github.com/openclaw/openclaw/blob/e07baefd0dcd839d218e654cc6a89262487e32a0/src/gateway/session-restart-resume.ts#L322), an archived session or one with another execution owner can still be skipped. The important omission is the lookup of the previous reply’s delivery owner. In the separate [user input path](https://github.com/openclaw/openclaw/blob/e07baefd0dcd839d218e654cc6a89262487e32a0/src/auto-reply/reply/reply-input-admission.ts#L82), <code>admitUserTurn</code> can persist approved input without first resolving the old delivery. The [issue closure](https://github.com/openclaw/openclaw/issues/187380#issuecomment-6489171515) also describes how ordinary incoming messages avoid that dependency. The reviewer checked source, not a running deployment.

## A regression test I’d want

Give a session an unresolved old delivery and no competing execution owner. Leave the delivery untouched. Submit a fresh message and check that it reaches the session. Separately, check that accepting the message didn’t manufacture a delivery receipt or resend the old reply.

Then put a real competing execution owner in place and exercise the restart path. The resume attempt should still yield. Otherwise a change that simply ignored every owner could look like a fix. Finally, remove that owner and give an eligible session a valid restart marker. Expect a restart event, so a system that always skips resumption can’t pass. These are proposed tests, not results.

If the next operation really depends on the outcome of the previous one, keep the ordering constraint. For this conversation, the useful distinction was simpler: **the system could accept the next question without claiming it had delivered the last answer.**

<h2>Related posts</h2>

<ul>
<li><a href="/jingxiao-cai-blog/why-a-model-probe-passed-and-the-next-check-failed.html">Why a Model Probe Passed and the Next Check Failed</a></li>
<li><a href="/jingxiao-cai-blog/who-returns-the-connection-when-await-is-cancelled.html">Who Returns the Connection When a Waiter Is Cancelled?</a></li>
  <li><a href="/jingxiao-cai-blog/newline-in-file-name-valid-backup-failed-verification.html">A Newline in a File Name Made a Valid Backup Fail Verification</a></li>
  <li><a href="/jingxiao-cai-blog/bounded-cost-report-should-not-wake-an-old-transcript.html">A Bounded Cost Report Should Not Wake an Old Transcript</a></li>
  <li><a href="/jingxiao-cai-blog/when-reply-exists-thread-stayed-silent-agent-ops.html">When the Reply Exists but the Thread Stayed Silent</a></li>
</ul>

<div class="author-box">
  <h3>About the Author</h3>
  <p>Jingxiao Cai works on distributed ML runtime systems and backend execution reliability, and writes about self-hosted agents and automation reliability.</p>
</div>

<footer>
  <h2>Comments</h2>
  <p>What event would make your next recovery pass decide differently?</p>
  <p><a href="/jingxiao-cai-blog/" class="back-link">← Back to Blog</a></p>
</footer>
<div class="utterances-wrapper" data-pagefind-ignore>
  <script src="https://utteranc.es/client.js" repo="anyech/jingxiao-cai-blog" issue-term="pathname" theme="github-light" crossorigin="anonymous" async></script>
</div>
