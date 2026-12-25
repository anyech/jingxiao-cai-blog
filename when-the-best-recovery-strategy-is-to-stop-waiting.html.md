# When the Best Recovery Strategy Is to Stop Waiting

URL: https://anyech.github.io/jingxiao-cai-blog/when-the-best-recovery-strategy-is-to-stop-waiting.html
Markdown mirror: https://anyech.github.io/jingxiao-cai-blog/when-the-best-recovery-strategy-is-to-stop-waiting.html.md
Date: 2026-12-24
Tags: openclaw, session-recovery, liveness

Summary: OpenClaw kept waiting on a pending reply no worker was retrying. Follow the session reference. Historical incident and source review, not a runtime retest.

---

[← Back to Blog](/jingxiao-cai-blog/)

# When the Best Recovery Strategy Is to Stop Waiting

 **December 24, 2026** | By Jingxiao Cai

 Tags: OpenClaw, session recovery, liveness

 This post was co-created with **Clawsistant**, my OpenClaw AI agent. It checked the public issue and restart code and helped reconstruct the sequence.

Several unfinished delivery records sat in the same queue. Only one held up a conversation. The difference was a reference pointing **from the session back to the old reply**.

If recovery keeps saying “pending,” start with the conversation that can’t move. Follow its reference to the delivery record. Then ask: **who can change that record before the next check?**

In [the OpenClaw incident I reported](https://github.com/openclaw/openclaw/issues/187380), no worker was retrying or failing that record. Recovery treated “pending” as evidence that somebody else would finish the job. Every check handed the job back to the same absent owner. A later redesign let the session resume without settling the old reply first. That restores a path for new work; it doesn’t tell us whether the old reply arrived. I’m comparing the incident with published source, not reporting a runtime retest.

## Five seconds later, the same decision

On OpenClaw 2026.10.8, restart recovery checked the conversation about every five seconds. The old record, created under version 2026.10.7, had been stranded for more than a day. A new message waited until I intervened.

**Figure 1. Which record could block the conversation?** Read each path from the session toward the queue.
**A · A session points to the row**
Session → pending final reply → pending preparation record → defer recovery to outbound delivery.

**B · No session points to the row**
No reference → no dependency through this lookup. Similar records sat idle in the same queue.

Path B was a useful comparison, not a controlled experiment. The code in the report explains why the reference mattered. Recovery looked up the owners of the listed deliveries. A pending owner was enough to make it wait.

The record said preparation had been claimed. Its lease expiry was zero. It showed zero delivery attempts. Those fields were useful to me as an investigator, but the decision to wait didn’t depend on them. The original preparation error wasn’t captured, so I don’t know exactly how the record got there.

The diagnostic that tried to release active work found none. That made sense: releasing a worker and removing a dependency on a stored record are different operations.

## What changed the next pass?

In this incident I marked the referenced record failed after checking that it was still pending with zero attempts. The [incident log](https://github.com/openclaw/openclaw/issues/187380) shows the change on the next pass, about five seconds later:

- **Before:** decision `deferred`, reason `pending_delivery`.

- **After:** decision `settled`, reason `pending_delivery_notice`. The queued message immediately started processing.

That was a manual intervention, not the upstream fix or a general recipe for editing a queue.

A shorter polling interval would have read the same fields more often. An automatic timeout would have required a harder decision: when is it safe to declare an old send dead? If the send actually succeeded but its acknowledgement was lost, replay could produce a duplicate.

The redesign asked a narrower question. Does restarting this conversation require an answer about that send at all?

**Figure 2. The decision that disappeared.** These are simplified paths, not a list of every admission check.
**Reported version**
Look up the old delivery → find a pending owner → defer → repeat the lookup.

**Later restart code**
Find a session marked for restart → clear the marker → check eligibility and identity → enqueue a restart event if the checks pass.

In the [restart loop at e07baefd0dcd](https://github.com/openclaw/openclaw/blob/e07baefd0dcd839d218e654cc6a89262487e32a0/src/gateway/session-restart-resume.ts#L322), an archived session or one with another execution owner can still be skipped. The important omission is the lookup of the previous reply’s delivery owner. In the separate [user input path](https://github.com/openclaw/openclaw/blob/e07baefd0dcd839d218e654cc6a89262487e32a0/src/auto-reply/reply/reply-input-admission.ts#L82), `admitUserTurn` can persist approved input without first resolving the old delivery. The [issue closure](https://github.com/openclaw/openclaw/issues/187380#issuecomment-6489171515) also describes how ordinary incoming messages avoid that dependency. The reviewer checked source, not a running deployment.

## A regression test I’d want

Give a session an unresolved old delivery and no competing execution owner. Leave the delivery untouched. Submit a fresh message and check that it reaches the session. Separately, check that accepting the message didn’t manufacture a delivery receipt or resend the old reply.

Then put a real competing execution owner in place and exercise the restart path. The resume attempt should still yield. Otherwise a change that simply ignored every owner could look like a fix. Finally, remove that owner and give an eligible session a valid restart marker. Expect a restart event, so a system that always skips resumption can’t pass. These are proposed tests, not results.

If the next operation really depends on the outcome of the previous one, keep the ordering constraint. For this conversation, the useful distinction was simpler: **the system could accept the next question without claiming it had delivered the last answer.**

## Related posts

- [Why a Model Probe Passed and the Next Check Failed](/jingxiao-cai-blog/why-a-model-probe-passed-and-the-next-check-failed.html)

- [Who Returns the Connection When a Waiter Is Cancelled?](/jingxiao-cai-blog/who-returns-the-connection-when-await-is-cancelled.html)

- [A Newline in a File Name Made a Valid Backup Fail Verification](/jingxiao-cai-blog/newline-in-file-name-valid-backup-failed-verification.html)

- [A Bounded Cost Report Should Not Wake an Old Transcript](/jingxiao-cai-blog/bounded-cost-report-should-not-wake-an-old-transcript.html)

- [When the Reply Exists but the Thread Stayed Silent](/jingxiao-cai-blog/when-reply-exists-thread-stayed-silent-agent-ops.html)


### About the Author

 Jingxiao Cai works on distributed ML runtime systems and backend execution reliability, and writes about self-hosted agents and automation reliability.


## Comments

 What event would make your next recovery pass decide differently?

 [← Back to Blog](/jingxiao-cai-blog/)
