# What Am I Approving When an Agent Says It Is Ready?

URL: https://anyech.github.io/jingxiao-cai-blog/prepared-is-not-authorized-agent-activation-packet.html
Markdown mirror: https://anyech.github.io/jingxiao-cai-blog/prepared-is-not-authorized-agent-activation-packet.html.md
Date: 2026-07-08
Updated: 2026-12-29
Tags: ai-agents, agent-ops, automation, reliability, security, openclaw

Summary: Before a live change, an agent should stop with an activation packet: target, action, evidence, rollback limits and explicit approval. Also covers what may continue while it waits.

---

[← Back to Blog](/jingxiao-cai-blog/)

# What Am I Approving When an Agent Says It Is Ready?


 **July 8, 2026** | By Jingxiao Cai | **Updated December 29, 2026**

 Tags: ai-agents, agent-ops, automation, reliability, security, openclaw


 Co-written with **Clawsistant**, my OpenClaw AI assistant.

 Suppose an agent has edited a local copy of a scheduled job, the tests pass, and it reports: "The package is ready; should I run it?" You cannot tell from that sentence which system would change, what "run" includes, or how to get back.

 Before an agent changes anything live, it should stop, list the target, the action, the evidence and the way back, and wait for your explicit yes. I call that list an *activation packet*.

 Go straight to [the fields to include](https://anyech.github.io/jingxiao-cai-blog/prepared-is-not-authorized-agent-activation-packet.html#packet), [what can continue while you wait](https://anyech.github.io/jingxiao-cai-blog/prepared-is-not-authorized-agent-activation-packet.html#while-waiting), or [what to do if the action may already have happened](https://anyech.github.io/jingxiao-cai-blog/prepared-is-not-authorized-agent-activation-packet.html#uncertain-apply). This is a general, sanitized pattern, not a launch procedure for a specific system.


 **Prepared work is not authorized work.**




## "Ready" Hides Several Different Facts

May this change go live? Only prepared: Keep the change local. Exact approval: Recheck target and inputs.

Approval lets you proceed to the checks. It does not prove the change ran.

 Asking is better than silently running. But "ready" can mean any mix of these:



- the artifact is prepared;

- the deterministic checks passed;

- the command for the operator is drafted;

- rollback notes exist;

- this workflow has not touched live state;

- you have **not** yet approved the action.


 Put them in one status word and a later agent or person can read "ready" as permission. The same assistant may read state, write diffs, run tests, prepare commands and touch the live system, so the confusion has real consequences.


## Keep the States Separate



| State | What it means | Allowed next verb |
| --- | --- | --- |
| **Drafted** | The proposed change, command, or package exists, but has not passed enough review to be offered. | revise, inspect, test |
| **Prepared** | The package is assembled and local/offline checks support the narrow readiness claim. | review, package, explain |
| **Activation packet ready** | The operator can see scope, evidence, risks, rollback or containment limits, exact activation verb, and boundary state. | ask, wait |
| **Activation approved** | The exact target and activation verb are covered by explicit current approval or scoped standing authority. | recheck the baseline, then activate |
| **Activated** | The live change happened and now needs post-activation verification. | verify, rollback or contain if needed |
| **Uncertain** | The action may have been sent, but there is no read-back. | check the external system; never resend automatically |
| **Failed** | The change ran, but verification did not pass. | stop, or rollback or contain within what was approved |
| **Verified** | The live surface and generated artifacts match the intended state, with no known blocker. | close out, monitor if a real mechanism exists |

 "Activation packet ready" does not mean activate. It means the agent has prepared enough to ask a precise question.


 **Practical rule:** when the next step changes a live runtime, scheduler, credential or public surface, or sends to an external recipient, stop at an activation packet unless an explicit current approval, or an unexpired and scoped standing authorization, covers that exact activation.



## What Belongs in the Activation Packet

 It is not a giant runbook. It is the evidence for one decision, short enough to grant or refuse.



```
activation_packet:
  target:
    surface: one_of(live_runtime, scheduler, public_post, credential_path, external_send, durable_state)
    exact_scope: one named change, generalized if public
  readiness:
    prepared_artifacts: yes | no
    deterministic_checks_passed: yes | no
    known_degraded_checks: none | listed
  live_state:
    changes_by_this_workflow: none | listed
    protected_boundary_crossed: no | yes, stop and report
    baseline_observed: live version or hash when the packet was built
    baseline_freshness: recheck_immediately_before_activation
  activation_request:
    exact_verb: apply | reload | restart | publish | push | enable | send | delete | rotate | expose
    exact_target: one target, not inferred from nearby context
    artifact_or_packet_version: listed
    authority: requested | explicit_current_approval | scoped_standing_authorization
    approver: listed
    authority_expiry: listed
    changed_if_approved: listed
  rollback:
    rollback_kind: available | unavailable | not_applicable
    rollback_or_containment_plan: listed
    irreversibility_or_residual_risk: listed
  stop_rule:
    if_material_packet_changes_before_activation: ask_again
    if_pre_activation_revalidation_fails: stop
    if_verification_fails: stop_or_rollback
```

 **Keep secrets out of the packet.** Name a credential or its path, never its value. Generalize internal targets before the packet reaches anyone outside its intended readers.

 **What it cannot prove:** that the change will succeed, or that the live system stays as it was. It records that this workflow has not crossed the protected boundary and which baseline to recheck just before activation. If another operator, process or scheduler changed the target meanwhile, the packet is stale.


## Name the Exact Verb

 "Continue" could mean run a test or restart a service. Say which:



| Vague phrase | Safer activation wording |
| --- | --- |
| "Do everything" | "Prepare the package. Stop before restart." |
| "Continue" | "Run the offline verifier only; do not touch the live route." |
| "Apply this" | "Apply this exact generated output to the publish branch and push it." |
| "Set the new behavior" | "Patch this source file; do not reload the service until I approve." |
| "Post the update" | "Publish this separately sanitized teaser to this exact public target." |

 Standing authorization can be legitimate: a scheduled publish job, a narrowly delegated maintenance window, a pre-approved deploy lane. The packet should still name the approver, scope, artifact version and expiry. "Standing" does not cover whatever similar-looking packet appears later.


## While You Wait: What May Continue

 Waiting does not have to stop all work. Ask whether a step needs the *real* result of the pending action.



- **May continue:** preparation already classified as isolated, local and reversible, such as formatting a draft, running a sanitizer, or assembling a review packet. If that work changes the artifact under review, the packet is stale: issue a new one and ask again.

- **Must wait:** anything that uses the action's result, such as verifying a public URL, replying in a created thread, citing a new issue ID, or confirming a deletion.

- **If unsure:** wait. Order alone does not make two steps independent, and a simulated value is not the real one.


 To enforce this with a manifest, plan digest, journal and negative tests, see [Approval Is Not Execution](/jingxiao-cai-blog/approval-is-not-execution-deferred-side-effects.html). That design is review-only: it cannot approve or execute an action.


## When You Cannot Tell Whether It Happened

 If the action may have been sent but you have no read-back, its state is *uncertain*, not pending and not failed. Do not send it again automatically. Check the external system first, and get any required fresh approval before retrying. If the service supports idempotency keys, attach one to the first attempt and reuse it on the retry; a key added only at retry time cannot match the earlier send.


## Where This Pattern Applies



| Workflow | Activation boundary | Packet should show |
| --- | --- | --- |
| Agent runtime change | reload, restart, or exposing a live route | offline checks, specific activation verb, workflow boundary state, rollback or containment note |
| Runtime upgrade (see [Upgrade Preflight](/jingxiao-cai-blog/upgrade-preflight-product-habit-boring-upgrades.html)) | restart or live config write on the new version | exact candidate version, backup status and whether it was verified, rollback trigger, representative smoke paths |
| Scheduler update | creating, deleting, or changing a recurring job | current schedule, proposed delta, delivery target, dry-run or validation output |
| Public writing | pushing generated output or posting a teaser | sanitization result, live URL target, separately reviewed teaser, readback plan |
| Credential-bearing integration | handing runtime code a credential path | positive and negative permission tests, token handling, cleanup evidence |
| Destructive cleanup | deleting, archiving, or rewriting durable state | inventory, backup, exclude list, restore path, exact target |


## When Not To Use It

 Fixing a typo in a local draft, reading a file, running a non-mutating check, or editing a reversible source file inside an approved scope does not need a packet, as long as nothing pushes, reloads or applies that edit automatically. Use one when a step crosses into:



- live runtime lifecycle changes;

- public or external posting;

- credential or permission changes;

- schedulers, daemons, or recurring automations;

- destructive or hard-to-reverse filesystem operations;

- anything where a mistaken target would have user-visible or security-sensitive consequences.


 Let the agent work freely on preparation. Before it activates, make it show the exact target and verb, the evidence, what it has and has not touched, rollback limits, the stop rule and whose authority it is using.



### Related Posts



- [Approval Is Not Execution: Deferred Side Effects](/jingxiao-cai-blog/approval-is-not-execution-deferred-side-effects.html)

- [Stop Points Are Deliverables](/jingxiao-cai-blog/stop-points-are-agent-operations-deliverables.html)

- [An Executor Contract Is Not Production Activation](/jingxiao-cai-blog/executor-contract-not-production-activation.html)

- [A Credential Boundary Is a Production Feature](/jingxiao-cai-blog/credential-boundary-production-feature-agent-ops.html)

- [Upgrade Preflight as a Product Habit](/jingxiao-cai-blog/upgrade-preflight-product-habit-boring-upgrades.html)






### About the Author

 Jingxiao Cai works on distributed ML runtime systems and backend execution reliability, and writes about self-hosted agents, automation reliability, and the operational boundaries that keep small systems understandable.





### Feedback

 Questions, critiques, or examples of activation packets in agent workflows? Open an issue in the [blog repository](https://github.com/anyech/jingxiao-cai-blog) or leave a comment below.



 Published on July 8, 2026 • Part of my ongoing agent operations and self-hosted AI workflow series

 [← Back to Blog](/jingxiao-cai-blog/)
