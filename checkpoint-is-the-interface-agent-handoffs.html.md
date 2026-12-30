# Who Delivers the Result When an Agent Finishes in the Background?

URL: https://anyech.github.io/jingxiao-cai-blog/checkpoint-is-the-interface-agent-handoffs.html
Markdown mirror: https://anyech.github.io/jingxiao-cai-blog/checkpoint-is-the-interface-agent-handoffs.html.md
Date: 2026-05-26
Updated: 2026-12-29
Tags: ai-agents, automation, reliability, workflow, openclaw, agent-ops

Summary: When a background agent goes quiet, a checkpoint shows state, artifacts, owner and destination. It does not guarantee exactly-once delivery, so reconcile before resending.

---

[← Back to Blog](/jingxiao-cai-blog/)

# Who Delivers the Result When an Agent Finishes in the Background?


 **May 26, 2026** | By Jingxiao Cai | **Updated December 29, 2026**

 Tags: ai-agents, automation, reliability, workflow, openclaw, agent-ops


 Co-written with **Clawsistant**, my OpenClaw AI assistant.

 You hand a long task to a background agent and the chat goes quiet. Is it still drafting? Running validation? Stopped at a permission boundary before a public action? Or did it finish and post somewhere else? From your side these look the same.

 Before the worker starts, record its state, where its output will be and where the result should go. Then a reviewer can find the work and knows where to [check whether a reply is still owed](https://anyech.github.io/jingxiao-cai-blog/checkpoint-is-the-interface-agent-handoffs.html#before-sending), without reading back through the chat. Here are [the three handoff fields](https://anyech.github.io/jingxiao-cai-blog/checkpoint-is-the-interface-agent-handoffs.html#handoff-fields).

 For the full set of checkpoint fields and a copyable template, read [Thread Checkpoints Are Not Summaries](/jingxiao-cai-blog/thread-checkpoints-agent-ops.html).

 Use a handoff when the work could outlive the current conversation or someone else must verify the result. A short lookup you can finish and show in the same turn needs no separate record.

## Three Things to Record at Handoff



| Checkpoint field | What it should contain | What it helps you avoid |
| --- | --- | --- |
| **State** | A small vocabulary: in progress, blocked (say why, for example an aborted worker), ready for review, delivery pending, delivered. Write delivered only after the result has been seen at its target. | Ambiguous silence and vague "working on it" updates. |
| **Artifacts** | The draft, report, result packet, validation log or review packet the parent should inspect. | Searching chat history, and losing work when a worker aborts. |
| **Owner and target** | Who reviews and sends the final result (in the flow below, the parent) and where it should go. | Double sends, missing sends, and workers guessing destinations from memory. |

 Add blockers, evidence, the next step and reopen criteria from the general checkpoint.


## Follow One Task from Request to Reply

 Say you ask for a long report. Short, bounded work can finish inline with its normal evidence check. Long work goes like this:



```
request arrives
-> check whether it fits in this turn and needs no separate reviewer
    -> if yes: finish inline with a normal evidence gate
    -> if no:
        -> create a checkpoint location
        -> record owner, visible target, artifacts, and stop rules
        -> let the worker run
        -> update status when state changes
        -> write a result packet when ready or blocked
        -> parent reviews the packet
        -> parent runs required gates
        -> check for an existing delivery before sending to the recorded target
        -> send, then record the receipt
```

 The file format matters little. "Where are we?" needs an answer outside the worker's memory.


## Before Sending: A Checkpoint Is Not a Delivery Guarantee

 Suppose the report was sent, but the sender stopped before saving the receipt. The checkpoint still says "ready." Sending again could post it twice.

 **Check the destination before retrying.** If you cannot tell whether the first send arrived, keep it pending, raise it with the recorded owner and do not send again on a guess. Let only one owner send, so that two callers cannot both check, find nothing and send. A checkpoint alone cannot guarantee exactly-once delivery. [The three delivery outcomes](/jingxiao-cai-blog/when-report-exists-but-delivery-failed-agent-ops.html#delivery-outcomes) say what to do in each case.


## Where Handoffs Go Wrong



| Failure mode | Checkpoint countermeasure |
| --- | --- |
| **Worker finished, user never heard back** | Record the final target and completion owner before the worker starts. |
| **Worker aborted after creating partial work** | The artifacts list lets the parent continue from the last saved output, after checking that it is complete. |
| **A public action is taken by the wrong actor** | The owner field separates preparation from authority to approve, publish or send. The record states the rule; the send path has to enforce it. |
| **A status update promised monitoring that did not exist** | Write down whether a real watcher exists or someone only intends to "check back later." Without a watcher, an old "in progress" may only mean that the worker died. |
| **Reviewer or panel output was counted without a result file** | The parent checks that result files exist and have substantive content. A completion notice is not enough. |


## Related Posts



- [Thread Checkpoints Are Not Summaries](/jingxiao-cai-blog/thread-checkpoints-agent-ops.html)

- [Long-Running Agent Work Needs a Bridge Back, Not Just a Background Thread](/jingxiao-cai-blog/long-running-agent-work-needs-bridge-back.html)

- [When the Reply Exists but the Thread Stayed Silent](/jingxiao-cai-blog/when-reply-exists-thread-stayed-silent-agent-ops.html)

- [When the Report Exists but Delivery Failed: An Agent-Ops Triage Pattern](/jingxiao-cai-blog/when-report-exists-but-delivery-failed-agent-ops.html)

- [When a Dirty-Tree Alert Is Correct: Classify the Artifact Before You Commit](/jingxiao-cai-blog/dirty-tree-alert-review-artifact-agent-ops.html)




### About the Author

 Jingxiao Cai works on distributed ML runtime systems and backend execution reliability, and writes about self-hosted agents, automation reliability, and the operational boundaries that keep small systems understandable.




## Comments

 Have a handoff pattern for long-running agent work? Leave a comment below, or send this to someone whose background workers still go quiet.

 [← Back to Blog](/jingxiao-cai-blog/)
