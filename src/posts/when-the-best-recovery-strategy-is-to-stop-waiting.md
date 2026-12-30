---
layout: post.njk
permalink: 'when-the-best-recovery-strategy-is-to-stop-waiting.html'
title: 'When the Best Recovery Strategy Is to Stop Waiting'
slug: 'when-the-best-recovery-strategy-is-to-stop-waiting'
description: 'A quiet OpenClaw conversation: restart recovery kept deferring to an old reply that nothing was retrying. An incident and source review; later code not rerun.'
summary: 'A quiet OpenClaw conversation: restart recovery kept deferring to an old reply that nothing was retrying. An incident and source review; later code not rerun.'
date: '2026-12-24'
topic: 'distributed-runtime-systems'
tags: ['openclaw', 'session-recovery', 'liveness']
keywords: ['OpenClaw 187380', 'restart recovery', 'delivery ownership']
canonical: &articleUrl 'https://anyech.github.io/jingxiao-cai-blog/when-the-best-recovery-strategy-is-to-stop-waiting.html'
citationUrl: *articleUrl
inFeed: true
inSitemap: true
feedTitle: 'When the Best Recovery Strategy Is to Stop Waiting'
feedDescription: 'A quiet OpenClaw conversation: restart recovery kept deferring to an old reply that nothing was retrying. An incident and source review; later code not rerun.'
feedPubDate: 'Thu, 24 Dec 2026 00:00:00 +0000'
updated: '2026-12-29'
sitemapLastmod: '2026-12-29'
---
<header>
  <a href="/jingxiao-cai-blog/" class="back-link">← Back to Blog</a>
  <h1>When the Best Recovery Strategy Is to Stop Waiting</h1>
  <div class="meta"><strong>December 24, 2026</strong> | By Jingxiao Cai | Updated December 29, 2026<br>
  <span class="tags">Tags: OpenClaw, session recovery, liveness</span></div>
  <div class="disclaimer">This post was co-created with <strong>Clawsistant</strong>, my OpenClaw AI agent. It checked the public issue and restart code and helped reconstruct the sequence.</div>
</header>

I sent a new message in a conversation with my OpenClaw agent, and no reply came. The system was still waiting to learn what had happened to an *older* reply. Nothing was working on that old reply any more, so the wait had no end.

This may be your problem if you run OpenClaw, one conversation has gone quiet, and restart recovery keeps logging `decision=deferred, reason=pending_delivery`. [My report](https://github.com/openclaw/openclaw/issues/187380) describes it on version 2026.10.8. I saw the failure. **I did not rerun the incident on a newer release.** The source comparison below shows where the old wait was removed; it cannot establish that an old reply was delivered.

If a conversation is stuck now, start with [what to check](#stuck-checklist). The rest explains [why the wait never ended](#wait-loop) and [what the redesign stopped asking](#redesign).

<h2 id="who-does-what">Who does what</h2>

Four parts matter here. All of them belong to the **Gateway**, OpenClaw's server process, or to what it stores.

- **Session:** the stored state of one conversation. It can point to a reply that is still waiting to be delivered.
- **Delivery record:** an entry in a queue, saved before OpenClaw sends a reply so that the send can be tracked. It has a status, such as `pending` or failed.
- **Outbound delivery:** the part that sends replies. It is expected to move a pending record forward.
- **Restart recovery:** the part that picks conversations back up after the Gateway restarts. It doesn't send the old reply. It decides what the session can do next.

The trouble lay in how these fit together. The session pointed at a record. Recovery saw that the record was pending and assumed outbound delivery would deal with it. Outbound delivery wasn't doing anything with it.

<h2 id="wait-loop">The same answer every five seconds</h2>

Restart recovery checked my conversation about every five seconds. Each time it followed the session's pointer, found the record still `pending`, left the job to outbound delivery and deferred. No worker was retrying the record or marking it failed. By the time I stepped in, the record had been stranded for more than a day. It was created under version 2026.10.7.

The queue held a few other records of the same shape. No session pointed to them, and they blocked nothing. Figure 1 compares the two cases. In this incident, a pending record mattered only when a session referred to it.

<figure>
<figcaption><strong>Figure 1. Which record could block the conversation?</strong> Read each path from the session toward the queue.</figcaption>
<p><strong>A · A session points to the record</strong><br>Session → pending final reply → pending preparation record → defer recovery to outbound delivery.</p>
<p><strong>B · No session points to the record</strong><br>No reference → no dependency through this lookup. Similar records sat idle in the same queue.</p>
</figure>

Path B was a useful comparison, not a controlled experiment.

**What the stuck record showed.** Its preparation, the step before sending, had been claimed. The claim's lease expiry was zero, and the record showed zero delivery attempts. Those fields helped me investigate, but recovery didn't use them to decide whether to keep waiting. I didn't capture the original preparation error, so I don't know exactly how the record got there. A diagnostic that tries to release active work found none, which fits: freeing a worker and removing a dependency on a stored record are different operations.

<h2 id="intervention">What unblocked it</h2>

In that incident I marked the pending record failed after checking its attempt count. The session entry still listed that delivery’s state as `unknown`, so the count did not show whether the old reply had arrived. That was a manual intervention, not a safe recipe for another installation. A zero count is not proof that a message never arrived. The [incident log](https://github.com/openclaw/openclaw/issues/187380) shows the change on the next pass:

- **Before:** decision <code>deferred</code>, reason <code>pending_delivery</code>.
- **After:** decision <code>settled</code>, reason <code>pending_delivery_notice</code>. My waiting new message, not the old reply, started processing at once. No duplicate notice about the old delivery went out, because that notice was already acknowledged.

This was one intervention on one record. It isn't the upstream fix, and I don't recommend editing a queue as a general remedy. A zero attempt count alone does not prove that the original reply never reached its destination. Check delivery and active workers first. If either is unknown, do not replay or discard the reply.

<h2 id="redesign">What changed upstream</h2>

Polling more often would only have read the same fields more often. A timeout raises a harder question: when is it safe to declare an old send dead? If the send succeeded and only its acknowledgement was lost, sending again could produce a duplicate.

A redesign of restart recovery asked something narrower: does this conversation need an answer about the old send before it can continue at all?

In the later code, recovery works from a **restart marker**, a flag on a session saying that it needs to resume. It asks for the resume by queueing a **restart event**. Figure 2 shows which step is gone.

<figure>
<figcaption><strong>Figure 2. The decision that disappeared.</strong> These are simplified paths, not a list of every admission check.</figcaption>
<p><strong>Reported version</strong><br>Look up the old delivery → find a pending owner → defer → repeat the lookup.</p>
<p><strong>Later restart code</strong><br>Find a session marked for restart → clear the marker → check eligibility and identity → enqueue a restart event if the checks pass.</p>
</figure>

In the [restart loop at e07baefd0dcd](https://github.com/openclaw/openclaw/blob/e07baefd0dcd839d218e654cc6a89262487e32a0/src/gateway/session-restart-resume.ts#L322), an archived session, or one that another execution already owns, can still be skipped. What is gone is the lookup of who owns delivery of the previous reply. Note that this loop clears the restart marker before it checks eligibility, so a skipped session does not keep the marker.

New messages have their own path. In the [path for user input](https://github.com/openclaw/openclaw/blob/e07baefd0dcd839d218e654cc6a89262487e32a0/src/auto-reply/reply/reply-input-admission.ts#L82), <code>admitUserTurn</code> can save approved input without first settling the old delivery. The [comment that closed the issue](https://github.com/openclaw/openclaw/issues/187380#issuecomment-6489171515) also describes how ordinary incoming messages avoid the dependency. That review read source. It didn't run a deployment.

**Keep the wait where order matters.** If your next operation really depends on the result of the previous one, such as a second step that must not run until the first is confirmed, keep the ordering rule. Here, the system could accept the next question without claiming that it had delivered the last answer.

<h2 id="stuck-checklist">If your conversation is stuck</h2>

1. Find the recovery log line for the quiet session and read the `reason`. A different reason points to a different problem.
2. Use read-only session and outbound logs to correlate the session, the old reply and its delivery receipt. If you cannot establish the delivery state, or whether a worker is still handling the record, stop and escalate with redacted evidence. Do not edit the queue or resend on a guess. If your version exposes the session fields, check whether that session’s `pendingFinalDelivery` points to a record that is still `pending`.
3. Test a release containing the redesign in isolation before considering an upgrade. Check new inbound work and the old reply separately. Git history shows that commit `e07baefd0dcd` is included in v2026.11.5 and in v2026.12.22. I haven't tested either release against this failure, and I didn't work out which release was the first to include it.
4. Don't replay or discard the old reply while you don't know whether it arrived or whether something is still sending it. Check the chat itself if that matters.

Removing the wait lets the conversation move again. It doesn't tell you what happened to the old reply.

<h2 id="tests">Tests I would write</h2>

These are proposed tests, not results.

- **A new message gets through.** Give a session an unresolved old delivery and no competing owner. Leave the delivery alone. Submit a new message and check that it reaches the session, that a run starts and that the run produces a reply.
- **Accepting is not delivering.** Check separately that accepting the message didn't create a delivery receipt for the old reply, resend it, or settle or discard its pending record.
- **A real owner still wins.** Add a competing execution owner and run the restart path. The resume attempt should yield. A change that ignored every owner must fail here.
- **Resume still happens.** Remove that owner and give an eligible session a valid restart marker. Expect a restart event, so that a system that never resumes can't pass.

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
