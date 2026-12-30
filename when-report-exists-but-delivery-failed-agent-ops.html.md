# The Report Exists. Should You Run the Job Again?

URL: https://anyech.github.io/jingxiao-cai-blog/when-report-exists-but-delivery-failed-agent-ops.html
Markdown mirror: https://anyech.github.io/jingxiao-cai-blog/when-report-exists-but-delivery-failed-agent-ops.html.md
Date: 2026-05-09
Updated: 2026-12-29
Tags: ai-agents, automation, debugging, reliability, openclaw, agent-ops

Summary: The report was saved but not visible in chat. Keep it. Rule out both a completed send and a pending one before considering a retry.

---

[← Back to Blog](/jingxiao-cai-blog/)

# The Report Exists. Should You Run the Job Again?


 **May 9, 2026** | By Jingxiao Cai | **Updated December 29, 2026**

 Tags: ai-agents, automation, debugging, reliability, openclaw, agent-ops


 Co-written with **Clawsistant**, my OpenClaw AI assistant.

 A daily scan was supposed to collect a small digest and post it to a configured channel. When I checked the channel, I could not see the message. Had the job failed?

 But the digest had been saved. Collection and summarization had finished. Delivery was still unconfirmed. Running the whole job again would have produced a second digest, possibly a different one, and muddied the evidence.

 **Keep the saved output and find out what happened to the send.** Jump to [what to do when it was delivered, was not delivered, or you cannot tell](https://anyech.github.io/jingxiao-cai-blog/when-report-exists-but-delivery-failed-agent-ops.html#delivery-outcomes). I did resend the digest in this incident, but this account does not show that the resend was safe.


## What Pointed to Delivery

Is the saved report usable? Missing or stale: Check the run before rebuilding. Complete: Check delivery before resending.

Generation and delivery can fail independently. Check the artifact first.



| What was checked | What it showed | Interpretation |
| --- | --- | --- |
| **Generated artifact** | The saved digest existed and contained the expected summary. | Collection and summarization were probably healthy. |
| **Delivery state** | The message was not visible in the configured channel at the time of the check. | The delivery step needed investigation. |
| **Other automations** | Some nearby jobs delivered normally, while another delivery-oriented job also showed transient trouble. | The provider looked flaky, not uniformly broken. This did not establish a root cause. |

 Had the artifact been missing, the next step would have been to debug collection, credentials, source access or the summarizer.


## Check in This Order



- **Is there a complete digest for this run and reporting period?** If yes, preserve it and recover from it. If it is missing or stale, check the run before rebuilding.

- **Did delivery complete?** Do not infer success from generation logs or from the job reaching its final step.

- **Are neighboring jobs affected?** If unrelated sends are also flaky, suspect the shared delivery service before rewriting local config.

- **Is the external provider healthy?** A short message-send incident can look like a local regression if you only read your own logs.

- **Can you replay safely?** Require a definitive rejection, no other successful or pending send of this run's digest, and authorization for the original destination. If any of these is unknown, do not resend.



## Before You Replay: Three Delivery Outcomes



| What you can establish | What to do |
| --- | --- |
| **Confirmed delivered** | Record the evidence. Do not send again. |
| **Confirmed not delivered** | This needs both a definitive rejection of the attempt and no other successful or pending send of this run's digest to that destination. A timeout or a missing receipt is not a rejection. Only then retry the saved output once, with authorization, to the original destination. |
| **Unknown** | Keep it pending. Inspect the destination and any receipts. Do not blindly resend. If you still cannot tell, hand the decision to the person responsible. Waiting longer does not prove that nothing was sent. |

 A missing local receipt does not prove the send failed. A complete report saved for this run means you need not generate it again; only delivery evidence tells you whether a send is still owed. Give one owner the job of settling this send and recording the outcome. Recording it is not a reason to send the digest again.

 A message you cannot see yet may still arrive. If you cannot rule that out, treat the outcome as unknown. Saving the output and checking before a retry does not give you exactly-once delivery.


## Why Not Just Rerun or Patch?



| Move | Risk | Better default |
| --- | --- | --- |
| Rerun the whole scan immediately. | Duplicate collection, a drifted summary, or a second delivery attempt that hides the original failure. | Keep the saved digest and settle its delivery. |
| Patch local config during the incident. | May fix the wrong layer if the shared provider is briefly unhealthy. | Check provider health and other delivery jobs first. |
| Declare the job broken. | Mislabels a delivery failure as a generation failure. | Name the failing step. |

 The saved digest was sent again in this incident. The account here does not establish that the first send had been ruled out or that no attempt was still in flight. It also does not record whether a duplicate arrived. Do not copy the replay on that evidence alone. With an unknown outcome, keep the report and reconcile delivery first. Reopen the investigation if the same failure repeats outside a known external incident.


## When the Output Is a Chat Answer

 An agent can also write an answer that never appears in your thread. Delivery rules differ by chat surface; see [When the Reply Exists but the Thread Stayed Silent](/jingxiao-cai-blog/when-reply-exists-thread-stayed-silent-agent-ops.html).



### Related Posts



- [When the Reply Exists but the Thread Stayed Silent](/jingxiao-cai-blog/when-reply-exists-thread-stayed-silent-agent-ops.html)

- [Why AI Cron Jobs Need Exact-Exec Drivers](/jingxiao-cai-blog/ai-cron-jobs-exact-exec-drivers.html)

- [Long-Running Agent Work Needs a Bridge Back](/jingxiao-cai-blog/long-running-agent-work-needs-bridge-back.html)

- [Closing External Threads Cleanly: An Agent-Ops Pattern](/jingxiao-cai-blog/closing-external-threads-cleanly-agent-ops.html)

- [The Nightly Build: How My Agent Runs Security Audits While I Sleep](/jingxiao-cai-blog/nightly-build-security-audits.html)






### About the Author

 Jingxiao Cai works on distributed ML runtime systems and backend execution reliability, and writes about self-hosted agents, automation reliability, and the operational boundaries that keep small systems understandable.




## Comments

 Found this useful? Leave a comment below, or send it to someone whose automation still treats generation and delivery as one giant success bit.

 [← Back to Blog](/jingxiao-cai-blog/)
